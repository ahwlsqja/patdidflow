# DogCatPaw VC/VP 완전한 플로우

## 목차
- [1. 펫 등록 플로우](#1-펫-등록-플로우)
- [2. 소유권 이전 플로우](#2-소유권-이전-플로우)
- [3. 공개 검증 플로우](#3-공개-검증-플로우)
- [4. NCP Storage 구조](#4-ncp-storage-구조)
- [5. VC 암호화/복호화](#5-vc-암호화복호화)

---

## 1. 펫 등록 플로우

### Mermaid Diagram

```mermaid
sequenceDiagram
    participant G as Guardian Dapp
    participant M as Model Server
    participant N as NCP Storage
    participant C as Smart Contract
    
    Note over G: Phase 1: 비문 등록
    G->>G: 1. Guardian 지갑 연결
    G->>G: 2. 비문 1-2장 촬영
    
    Note over M: Phase 2: Feature Extraction
    G->>M: POST /extract-features
    M->>M: 3. ResNet 처리
    M->>M: 4. Feature vector (512-dim)
    M->>M: 5. PostgreSQL 저장
    M-->>G: featureVector, vectorId
    
    Note over G: Phase 3: DID 생성
    G->>G: 6. featureHash = keccak256
    G->>G: 7. biometricAddr = derive
    G->>G: 8. petDID 생성
    
    Note over C: Phase 4: 온체인 등록
    G->>C: registerPetDID()
    C->>C: 9. DIDDocument 생성
    C->>C: 10. BiometricData 저장
    C-->>G: txHash
    
    Note over G: Phase 5: VC 생성
    G->>G: 11. petIdentityVC (JWT)
    G->>G: 12. guardianshipVC (JWT)
    
    Note over N: Phase 6: VC 저장
    G->>G: 13. AES-256 암호화
    G->>N: PUT identity.jwt
    N-->>G: 200 OK
    G->>N: PUT guardianship.jwt
    N-->>G: 200 OK
    
    Note over C: Phase 7: 해시 등록
    G->>C: registerCredential(hash)
    C-->>G: registered
    
    Note over G: Phase 8: 완료
    G->>G: IndexedDB 캐시
    G-->>G: ✅ 등록 완료
```

### 상세 단계

#### Phase 1-2: 비문 등록 및 Feature Extraction
```
1. Guardian 지갑 연결 (MetaMask/WalletConnect)
2. 펫 비문 1-2장 촬영 (카메라 인터페이스)
3. Model Server로 전송
   POST /api/extract-features
   Content-Type: multipart/form-data
   Body: { noseprints: File[] }
   
4. Model Server 처리:
   - 이미지 전처리 (resize, normalize)
   - ResNet 모델 inference
   - Feature vector 생성 (512-dimensional)
   
5. PostgreSQL 저장:
   INSERT INTO biometric_features (
     vector_id,
     feature_vector_1,
     feature_vector_2,
     created_at
   )
   
6. Response:
   {
     featureVector: Float32Array(512),
     vectorId: "vec_abc123",
     confidence: 0.95
   }
```

#### Phase 3: DID 생성
```javascript
// Client-side
const featureHash = ethers.keccak256(
  ethers.toUtf8Bytes(JSON.stringify(featureVector))
);

const biometricAddress = ethers.getAddress(
  '0x' + featureHash.slice(26)  // Last 20 bytes
);

const petDID = `did:ethr:besu:0x${biometricAddress.slice(2)}`;
```

#### Phase 4: 온체인 등록
```solidity
// Smart Contract Call
contract.registerPetDID(
  petDID,                    // "did:ethr:besu:0x..."
  featureHash,               // bytes32
  vectorId,                  // "vec_abc123"
  2,                         // sample count
  "dog",                     // species
  "ncp://dogcatpawdid/..."  // metadata URI
)

// Contract 내부:
identities[identity] = DIDDocument({
  identity: keccak256(biometricAddress),
  biometricOwner: biometricAddress,
  controller: msg.sender,
  created: block.timestamp,
  updated: block.timestamp,
  exists: true
});

biometricData[identity] = BiometricData({
  featureVectorHash: featureHash,
  modelServerReference: vectorId,
  sampleCount: 2,
  registrationTime: block.timestamp
});
```

#### Phase 5: VC 생성
```typescript
// Pet Identity VC (Self-Issued)
import * as didJWT from 'did-jwt';

const petIdentityVC = await didJWT.createJWT(
  {
    sub: petDID,
    iss: petDID,  // Self-issued
    nbf: Math.floor(Date.now() / 1000),
    vc: {
      '@context': ['https://www.w3.org/2018/credentials/v1'],
      type: ['VerifiableCredential', 'PetIdentityCredential'],
      credentialSubject: {
        id: petDID,
        species: 'dog',
        biometricHash: featureHash,
        modelServerReference: vectorId,
        registrationDate: new Date().toISOString()
      }
    }
  },
  {
    issuer: petDID,
    signer: guardianSigner,  // Guardian이 대리 서명
    alg: 'ES256K'
  }
);

// Guardianship VC
const guardianshipVC = await didJWT.createJWT(
  {
    sub: petDID,
    iss: guardianDID,
    nbf: Math.floor(Date.now() / 1000),
    vc: {
      '@context': ['https://www.w3.org/2018/credentials/v1'],
      type: ['VerifiableCredential', 'GuardianshipCredential'],
      credentialSubject: {
        id: petDID,
        guardian: guardianDID,
        guardianshipType: 'primary',
        permissions: ['transfer', 'medical', 'emergency']
      }
    }
  },
  {
    issuer: guardianDID,
    signer: guardianSigner,
    alg: 'ES256K'
  }
);
```

#### Phase 6: VC 저장 (NCP)
```typescript
import { createCipheriv, pbkdf2Sync, randomBytes } from 'crypto';
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';

// 1. 암호화 키 유도
const message = `Encryption key for ${guardianAddress}`;
const signature = await wallet.signMessage(message);
const key = pbkdf2Sync(signature, guardianAddress, 100000, 32, 'sha256');

// 2. AES-256-GCM 암호화
const iv = randomBytes(16);
const cipher = createCipheriv('aes-256-gcm', key, iv);
let encrypted = cipher.update(petIdentityVC, 'utf8', 'hex');
encrypted += cipher.final('hex');
const authTag = cipher.getAuthTag();

const encryptedData = JSON.stringify({
  encrypted,
  iv: iv.toString('hex'),
  authTag: authTag.toString('hex'),
  timestamp: Date.now()
});

// 3. NCP 업로드
await s3Client.send(new PutObjectCommand({
  Bucket: 'dogcatpawdid',
  Key: `credentials/${guardianAddress}/${petDID}-identity.jwt`,
  Body: encryptedData,
  ContentType: 'application/json'
}));

// 4. Guardianship VC도 동일하게 저장
await s3Client.send(new PutObjectCommand({
  Bucket: 'dogcatpawdid',
  Key: `credentials/${guardianAddress}/${petDID}-guardianship.jwt`,
  Body: encryptedGuardianshipData,
  ContentType: 'application/json'
}));
```

#### Phase 7: VC 해시 온체인 등록
```typescript
const identityVCHash = ethers.keccak256(
  ethers.toUtf8Bytes(petIdentityVC)
);

await contract.registerCredential(
  identityVCHash,
  'PetIdentity',
  biometricAddress,
  0  // never expires
);

const guardianshipVCHash = ethers.keccak256(
  ethers.toUtf8Bytes(guardianshipVC)
);

await contract.registerCredential(
  guardianshipVCHash,
  'Guardianship',
  biometricAddress,
  0
);
```

#### Phase 8: 로컬 캐시
```typescript
// IndexedDB 저장 (오프라인 접근용)
const db = await openDB('dogcatpaw-credentials', 1, {
  upgrade(db) {
    db.createObjectStore('credentials', { keyPath: 'id' });
  }
});

await db.put('credentials', {
  id: `${petDID}-identity`,
  vcJWT: petIdentityVC,
  type: 'PetIdentity',
  petDID,
  createdAt: Date.now()
});

await db.put('credentials', {
  id: `${petDID}-guardianship`,
  vcJWT: guardianshipVC,
  type: 'Guardianship',
  petDID,
  createdAt: Date.now()
});
```

---

## 2. 소유권 이전 플로우

### Mermaid Diagram

```mermaid
sequenceDiagram
    participant O as Old Guardian
    participant S as Shelter/New Guardian
    participant M as Model Server
    participant N as NCP Storage
    participant C as Smart Contract
    
    Note over S: Phase 1: 이전 시작
    S->>S: 1. 지갑 연결
    S->>C: initiateTransfer(petDID, newAddr)
    C->>C: 2. 이전 대기 상태
    C-->>O: Event: TransferRequested
    
    Note over O: Phase 2: VP 생성 준비
    O->>O: 3. Challenge 생성 (nonce)
    O->>O: 4. 펫 비문 스캔
    
    O->>M: POST /verify
    M->>M: 5. Similarity 계산
    M->>M: 6. BiometricVC 생성 (24h)
    M-->>O: biometricVC, signature
    
    Note over N: Phase 3: VC 로드
    O->>N: GET identity.jwt
    N-->>O: encrypted identity VC
    O->>N: GET guardianship.jwt
    N-->>O: encrypted guardianship VC
    
    O->>O: 7. 복호화
    
    Note over O: Phase 4: VP 조립
    O->>O: 8. VP = createJWT({<br/>  vp: [identityVC, guardianshipVC, biometricVC]<br/>})
    O->>O: 9. Guardian 서명
    
    Note over S: Phase 5: VP 검증
    O->>S: VP JWT 전송
    S->>S: 10. VP 파싱
    S->>C: isCredentialValid(hash1)
    C-->>S: true
    S->>C: isCredentialValid(hash2)
    C-->>S: true
    S->>S: 11. Challenge 확인
    S->>S: 12. 만료시간 확인
    S->>S: 13. Similarity >= 85%
    
    Note over S: Phase 6: Shelter 재확인
    S->>S: 14. 펫 비문 스캔
    S->>M: POST /verify
    M-->>S: similarity: 89%
    
    Note over C: Phase 7: 이전 완료
    S->>C: completeTransfer(petDID, proof)
    C->>C: 15. controller 변경
    C->>C: 16. Event 발행
    C-->>S: Transfer completed
    
    Note over N: Phase 8: VC 재발급
    S->>S: 17. newGuardianshipVC 생성
    S->>N: PUT new guardianship.jwt
    N-->>S: 200 OK
    S->>C: registerCredential(newHash)
    
    S->>N: DELETE old guardianship.jwt
    S-->>S: ✅ 이전 완료
```

### 상세 단계

#### Phase 1-2: 이전 시작 및 VP 생성 준비
```typescript
// Shelter/New Guardian
await contract.initiateTransfer(
  petDID,
  newGuardianAddress
);

// Event Listener (Old Guardian)
contract.on('TransferRequested', (petDID, from, to) => {
  // Old Guardian 앱에 알림
  notifyUser(`${petDID} 이전 요청이 들어왔습니다.`);
});

// Old Guardian: Challenge 생성
const challenge = {
  nonce: ethers.hexlify(ethers.randomBytes(32)),
  timestamp: Date.now(),
  expiresAt: Date.now() + 300000  // 5분
};

// 펫 비문 스캔 및 검증
const noseprintImage = await captureNoseprint();
const verification = await modelServerClient.verify(
  noseprintImage,
  petDID
);

// Model Server가 Biometric VC 발급
const biometricVC = verification.biometricVC;  // 24시간 유효
```

#### Phase 3-4: VC 로드 및 VP 조립
```typescript
// NCP에서 VC 로드
const identityVCEncrypted = await ncpClient.getObject(
  'dogcatpawdid',
  `credentials/${oldGuardianAddress}/${petDID}-identity.jwt`
);

const guardianshipVCEncrypted = await ncpClient.getObject(
  'dogcatpawdid',
  `credentials/${oldGuardianAddress}/${petDID}-guardianship.jwt`
);

// 복호화
const key = await deriveEncryptionKey(oldGuardianAddress);
const identityVC = await decrypt(identityVCEncrypted, key);
const guardianshipVC = await decrypt(guardianshipVCEncrypted, key);

// VP 생성
const vpPayload = {
  vp: {
    '@context': ['https://www.w3.org/2018/credentials/v1'],
    type: ['VerifiablePresentation'],
    verifiableCredential: [
      identityVC,
      guardianshipVC,
      biometricVC  // 실시간 검증 결과
    ]
  },
  iss: oldGuardianDID,
  aud: shelterDID,
  nbf: Math.floor(Date.now() / 1000),
  exp: Math.floor(Date.now() / 1000) + 300,  // 5분
  nonce: challenge.nonce
};

const vpJWT = await didJWT.createJWT(
  vpPayload,
  {
    issuer: oldGuardianDID,
    signer: oldGuardianSigner,
    alg: 'ES256K'
  }
);
```

#### Phase 5: VP 검증
```typescript
// Shelter가 VP 검증
import * as didJWT from 'did-jwt';
import { Resolver } from 'did-resolver';

const resolver = new Resolver({
  ethr: getResolver({
    networks: [{
      name: 'besu',
      rpcUrl: BESU_RPC_URL,
      registry: PET_DID_REGISTRY_ADDRESS
    }]
  }).ethr
});

// 1. VP JWT 검증
const verifiedVP = await didJWT.verifyJWT(vpJWT, {
  resolver,
  audience: shelterDID
});

// 2. Challenge 확인
if (verifiedVP.payload.nonce !== challenge.nonce) {
  throw new Error('Invalid challenge nonce');
}

// 3. 만료 확인
if (verifiedVP.payload.exp < Date.now() / 1000) {
  throw new Error('VP expired');
}

// 4. 포함된 VC들 검증
const vcs = verifiedVP.payload.vp.verifiableCredential;

for (const vcJWT of vcs) {
  // VC JWT 검증
  const verifiedVC = await didJWT.verifyJWT(vcJWT, { resolver });
  
  // 온체인 해시 확인
  const vcHash = ethers.keccak256(ethers.toUtf8Bytes(vcJWT));
  const isValid = await contract.isCredentialValid(vcHash);
  
  if (!isValid) {
    throw new Error(`Invalid credential: ${vcHash}`);
  }
}

// 5. Biometric similarity 확인
const biometricVC = vcs.find(vc => 
  vc.includes('BiometricVerificationCredential')
);
const similarity = extractSimilarity(biometricVC);

if (similarity < 85) {
  throw new Error('Biometric similarity too low');
}
```

#### Phase 6-7: Shelter 재확인 및 이전 완료
```typescript
// Shelter가 직접 펫 비문 스캔 (동일 펫 확인)
const shelterNoseprint = await captureNoseprint();
const shelterVerification = await modelServerClient.verify(
  shelterNoseprint,
  petDID
);

if (shelterVerification.similarity < 85) {
  throw new Error('Pet identity mismatch');
}

// 온체인 이전 완료
await contract.completeTransfer(
  petDID,
  shelterVerification.signature
);

// Contract 내부:
// identities[identity].controller = newGuardianAddress
// Event: TransferCompleted(petDID, oldGuardian, newGuardian)
```

#### Phase 8: VC 재발급
```typescript
// 새 Guardianship VC 생성
const newGuardianshipVC = await didJWT.createJWT(
  {
    sub: petDID,
    iss: shelterDID,
    nbf: Math.floor(Date.now() / 1000),
    vc: {
      '@context': ['https://www.w3.org/2018/credentials/v1'],
      type: ['VerifiableCredential', 'GuardianshipCredential'],
      credentialSubject: {
        id: petDID,
        guardian: shelterDID,
        guardianshipType: 'shelter',
        transferDate: new Date().toISOString(),
        previousGuardian: oldGuardianDID
      }
    }
  },
  {
    issuer: shelterDID,
    signer: shelterSigner,
    alg: 'ES256K'
  }
);

// NCP에 저장
await ncpClient.putObject(
  'dogcatpawdid',
  `credentials/${shelterAddress}/${petDID}-guardianship.jwt`,
  await encrypt(newGuardianshipVC, shelterKey)
);

// 온체인 해시 등록
const newHash = ethers.keccak256(ethers.toUtf8Bytes(newGuardianshipVC));
await contract.registerCredential(newHash, 'Guardianship', biometricAddress, 0);

// 구 Guardian의 VC 삭제 (optional)
await ncpClient.deleteObject(
  'dogcatpawdid',
  `credentials/${oldGuardianAddress}/${petDID}-guardianship.jwt`
);
```

---

## 3. 공개 검증 플로우

### Mermaid Diagram

```mermaid
sequenceDiagram
    participant P as Public User
    participant M as Model Server
    participant C as Smart Contract
    participant N as NCP Storage
    
    Note over P: Phase 1: 유기견 발견
    P->>P: 1. DID Dapp 접속
    P->>P: 2. 펫 비문 스캔
    
    Note over M: Phase 2: 비문 검증
    P->>M: POST /verify-public
    M->>M: 3. Feature extraction
    M->>M: 4. 전체 DB 비교 (brute-force)
    M->>M: 5. 최고 유사도 찾기
    M-->>P: petDID, similarity: 91%
    
    Note over C: Phase 3: 펫 정보 조회
    P->>C: getDIDDocument(petDID)
    C-->>P: biometricOwner, controller
    
    P->>C: getEmergencyInfo(petDID)
    C-->>P: species, emergencyContact
    
    Note over C: Phase 4: 접근 로그
    P->>C: logEmergencyAccess(petDID, location)
    C->>C: 6. Event 발행
    C-->>P: logged
    
    Note over C: Phase 5: Guardian 알림
    C->>C: Event: EmergencyAccessed
    Note over C: Guardian 앱이 모니터링
    
    P-->>P: ✅ 긴급 연락처 표시
```

### 상세 단계

#### Phase 1-2: 유기견 발견 및 비문 검증
```typescript
// Public User (인증 불필요)
const noseprintImage = await captureNoseprint();

// Model Server: 전체 DB 검색
const response = await fetch('/api/verify-public', {
  method: 'POST',
  body: formData
});

// Model Server 내부:
async function verifyPublic(noseprintImage: File) {
  // 1. Feature extraction
  const newFeature = await extractFeatures(noseprintImage);
  
  // 2. 전체 등록된 펫과 비교
  const allVectors = await db.query(
    'SELECT vector_id, pet_did, feature_vector_1, feature_vector_2 FROM biometric_features'
  );
  
  let bestMatch = { petDID: null, similarity: 0 };
  
  for (const row of allVectors) {
    const sim1 = cosineSimilarity(newFeature, row.feature_vector_1);
    const sim2 = row.feature_vector_2 
      ? cosineSimilarity(newFeature, row.feature_vector_2)
      : 0;
    
    const maxSimilarity = Math.max(sim1, sim2);
    
    if (maxSimilarity > bestMatch.similarity) {
      bestMatch = {
        petDID: row.pet_did,
        similarity: maxSimilarity
      };
    }
  }
  
  if (bestMatch.similarity < 85) {
    throw new Error('No matching pet found');
  }
  
  return bestMatch;
}
```

#### Phase 3: 펫 정보 조회
```typescript
// 온체인 DID Document 조회
const didDocument = await contract.getDIDDocument(petDID);
// {
//   biometricOwner: "0x123...",
//   controller: "0xabc...",  // 현재 Guardian
//   created: 1234567890,
//   updated: 1234567890,
//   exists: true
// }

// 긴급 정보 조회 (공개 정보만)
const emergencyInfo = await contract.getEmergencyInfo(petDID);
// {
//   species: "dog",
//   emergencyContact: "010-1234-5678",
//   metadataURI: "ncp://dogcatpawdid/public-metadata/..."
// }

// NCP에서 공개 메타데이터 조회
const publicMetadata = await ncpClient.getObject(
  'dogcatpawdid',
  `public-metadata/${petDID}/profile.json`
);
// {
//   name: "Max",
//   species: "Golden Retriever",
//   profileImage: "ipfs://...",
//   emergencyContact: "010-1234-5678",
//   emergencyMessage: "Please contact owner if found"
// }
```

#### Phase 4-5: 접근 로그 및 Guardian 알림
```typescript
// 긴급 접근 로그 기록
await contract.logEmergencyAccess(
  petDID,
  { lat: 37.5665, lon: 126.9780 },  // 위치
  'found'  // purpose
);

// Contract 내부:
struct EmergencyAccessLog {
  address accessor;
  uint256 timestamp;
  string location;
  string purpose;
}

mapping(bytes32 => EmergencyAccessLog[]) private emergencyLogs;

function logEmergencyAccess(
  string memory _petDID,
  string memory _location,
  string memory _purpose
) external {
  bytes32 identity = didToIdentity[_petDID];
  
  emergencyLogs[identity].push(EmergencyAccessLog({
    accessor: msg.sender,
    timestamp: block.timestamp,
    location: _location,
    purpose: _purpose
  }));
  
  emit EmergencyAccessed(_petDID, msg.sender, _location);
}

// Guardian 앱 - Event Listener
contract.on('EmergencyAccessed', (petDID, accessor, location) => {
  // Push notification 발송
  sendPushNotification(guardian, {
    title: '긴급: 펫이 발견되었습니다',
    body: `${petDID}가 ${location}에서 발견되었습니다.`,
    data: { petDID, accessor, location }
  });
  
  // 앱 내 알림 표시
  showInAppNotification({
    type: 'emergency',
    petDID,
    message: `누군가 ${location}에서 ${petDID}를 발견했습니다.`,
    timestamp: Date.now()
  });
});
```

---

## 4. NCP Storage 구조

### 전체 버킷 구조

```
dogcatpawdid/
│
├── credentials/                          # 암호화된 VC 저장소
│   ├── 0xGuardianAddress1/
│   │   ├── metadata.json                # Guardian 메타데이터
│   │   │   {
│   │   │     "address": "0xGuardianAddress1",
│   │   │     "pets": [
│   │   │       "did:ethr:besu:0xabc...",
│   │   │       "did:ethr:besu:0xdef..."
│   │   │     ],
│   │   │     "encryptionMethod": "AES-256-GCM",
│   │   │     "keyDerivation": "PBKDF2-SHA256",
│   │   │     "lastSync": "2025-09-30T12:00:00Z",
│   │   │     "createdAt": "2025-09-01T00:00:00Z"
│   │   │   }
│   │   │
│   │   ├── did-ethr-besu-0xabc-identity.jwt     # Pet Identity VC
│   │   │   {
│   │   │     "encrypted": "a3f2b1c4d5e6...",
│   │   │     "iv": "1234567890abcdef",
│   │   │     "authTag": "fedcba0987654321",
│   │   │     "timestamp": 1727683200000
│   │   │   }
│   │   │
│   │   ├── did-ethr-besu-0xabc-guardianship.jwt # Guardianship VC
│   │   └── did-ethr-besu-0xdef-identity.jwt
│   │
│   ├── 0xGuardianAddress2/
│   │   └── ...
│   │
│   └── 0xShelterAddress1/
│       ├── metadata.json
│       ├── did-ethr-besu-0xghi-identity.jwt
│       └── did-ethr-besu-0xghi-guardianship.jwt
│
├── verification-cache/                   # 단기 Biometric VC (24h TTL)
│   ├── did-ethr-besu-0xabc/
│   │   ├── 2025-09-30T12-00-00-biometric.jwt
│   │   │   {
│   │   │     "vcJWT": "eyJhbGciOi...",
│   │   │     "similarity": 92,
│   │   │     "purpose": "ownership_transfer",
│   │   │     "expiresAt": 1727769600000  # 24h later
│   │   │   }
│   │   │
│   │   └── 2025-09-30T15-30-00-biometric.jwt
│   │
│   └── did-ethr-besu-0xdef/
│       └── ...
│
├── public-metadata/                      # 비암호화 공개 정보
│   ├── did-ethr-besu-0xabc/
│   │   └── profile.json
│   │       {
│   │         "petDID": "did:ethr:besu:0xabc...",
│   │         "name": "Max",
│   │         "species": "Golden Retriever",
│   │         "profileImage": "ipfs://Qm...",
│   │         "emergencyContact": "010-1234-5678",
│   │         "emergencyMessage": "If found, please contact owner",
│   │         "publicAttributes": {
│   │           "color": "golden",
│   │           "age": "3 years"
│   │         }
│   │       }
│   │
│   └── did-ethr-besu-0xdef/
│       └── profile.json
│
└── backups/                              # 정기 백업
    ├── 2025-09/
    │   ├── 2025-09-01-credentials-backup.tar.gz
    │   └── 2025-09-15-credentials-backup.tar.gz
    │
    └── 2025-10/
        └── ...
```

### NCP 접근 정책 (S3 Bucket Policy)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowDappReadWrite",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT_ID:user/dogcatpaw-dapp"
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::dogcatpawdid/credentials/*"
    },
    {
      "Sid": "AllowModelServerReadWrite",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT_ID:user/model-server"
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::dogcatpawdid/verification-cache/*"
    },
    {
      "Sid": "AllowPublicReadMetadata",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::dogcatpawdid/public-metadata/*"
    }
  ]
}
```

### Lifecycle 정책

```json
{
  "Rules": [
    {
      "Id": "DeleteExpiredBiometricVC",
      "Status": "Enabled",
      "Prefix": "verification-cache/",
      "Expiration": {
        "Days": 1
      }
    },
    {
      "Id": "ArchiveOldCredentials",
      "Status": "Enabled",
      "Prefix": "credentials/",
      "Transitions": [
        {
          "Days": 365,
          "StorageClass": "GLACIER"
        }
      ]
    }
  ]
}
```

---

## 5. VC 암호화/복호화

### 암호화 전체 코드

```typescript
// lib/storage/ncp-credential-storage.ts

import { S3Client, PutObjectCommand, GetObjectCommand, DeleteObjectCommand } from '@aws-sdk/client-s3';
import { createCipheriv, createDecipheriv, pbkdf2Sync, randomBytes } from 'crypto';
import { ethers } from 'ethers';

interface EncryptedCredential {
  encrypted: string;
  iv: string;
  authTag: string;
  timestamp: number;
  version: string;
}

export class NCPCredentialStorage {
  private s3Client: S3Client;
  private bucketName = 'dogcatpawdid';
  
  constructor() {
    this.s3Client = new S3Client({
      region: 'kr-standard',
      endpoint: 'https://kr.object.ncloudstorage.com',
      credentials: {
        accessKeyId: process.env.NCP_ACCESS_KEY!,
        secretAccessKey: process.env.NCP_SECRET_KEY!
      }
    });
  }

  /**
   * Guardian 지갑에서 암호화 키 유도
   * PBKDF2를 사용하여 deterministic하게 키 생성
   */
  async deriveEncryptionKey(
    guardianAddress: string,
    wallet: ethers.Wallet
  ): Promise<Buffer> {
    // Guardian의 서명을 entropy로 사용
    const message = `DogCatPaw Encryption Key Derivation for ${guardianAddress}`;
    const signature = await wallet.signMessage(message);
    
    // PBKDF2로 강력한 키 생성
    const key = pbkdf2Sync(
      signature,                    // password
      guardianAddress.toLowerCase(), // salt
      100000,                       // iterations (OWASP 권장)
      32,                           // key length (256 bits)
      'sha256'                      // hash algorithm
    );
    
    return key;
  }

  /**
   * VC를 암호화하여 NCP에 저장
   */
  async saveCredential(
    vcJWT: string,
    petDID: string,
    guardianAddress: string,
    credentialType: 'identity' | 'guardianship' | 'biometric',
    wallet: ethers.Wallet
  ): Promise<string> {
    
    // 1. 암호화 키 유도
    const key = await this.deriveEncryptionKey(guardianAddress, wallet);
    
    // 2. 랜덤 IV 생성 (Initialization Vector)
    const iv = randomBytes(16);
    
    // 3. AES-256-GCM 암호화
    const cipher = createCipheriv('aes-256-gcm', key, iv);
    let encrypted = cipher.update(vcJWT, 'utf8', 'hex');
    encrypted += cipher.final('hex');
    
    // 4. Authentication Tag 추출 (무결성 검증용)
    const authTag = cipher.getAuthTag();
    
    // 5. 암호화된 데이터 패키징
    const encryptedData: EncryptedCredential = {
      encrypted,
      iv: iv.toString('hex'),
      authTag: authTag.toString('hex'),
      timestamp: Date.now(),
      version: '1.0'
    };
    
    // 6. NCP Object Storage에 업로드
    const objectKey = `credentials/${guardianAddress}/${petDID}-${credentialType}.jwt`;
    
    await this.s3Client.send(new PutObjectCommand({
      Bucket: this.bucketName,
      Key: objectKey,
      Body: JSON.stringify(encryptedData),
      ContentType: 'application/json',
      Metadata: {
        petDID,
        credentialType,
        guardianAddress,
        encryptionMethod: 'AES-256-GCM',
        version: '1.0'
      }
    }));
    
    console.log(`✅ VC saved to NCP: ${objectKey}`);
    return objectKey;
  }

  /**
   * NCP에서 VC를 조회하고 복호화
   */
  async getCredential(
    petDID: string,
    guardianAddress: string,
    credentialType: 'identity' | 'guardianship' | 'biometric',
    wallet: ethers.Wallet
  ): Promise<string> {
    
    // 1. NCP에서 암호화된 데이터 다운로드
    const objectKey = `credentials/${guardianAddress}/${petDID}-${credentialType}.jwt`;
    
    const response = await this.s3Client.send(new GetObjectCommand({
      Bucket: this.bucketName,
      Key: objectKey
    }));
    
    if (!response.Body) {
      throw new Error(`Credential not found: ${objectKey}`);
    }
    
    const bodyString = await response.Body.transformToString();
    const encryptedData: EncryptedCredential = JSON.parse(bodyString);
    
    // 2. 복호화 키 유도 (저장 시와 동일한 방법)
    const decryptionKey = await this.deriveEncryptionKey(guardianAddress, wallet);
    
    // 3. AES-256-GCM 복호화
    const decipher = createDecipheriv(
      'aes-256-gcm',
      decryptionKey,
      Buffer.from(encryptedData.iv, 'hex')
    );
    
    // 4. Authentication Tag 설정
    decipher.setAuthTag(Buffer.from(encryptedData.authTag, 'hex'));
    
    // 5. 복호화 수행
    let decrypted: string;
    try {
      decrypted = decipher.update(encryptedData.encrypted, 'hex', 'utf8');
      decrypted += decipher.final('utf8');
    } catch (error) {
      throw new Error('Decryption failed: Invalid key or corrupted data');
    }
    
    console.log(`✅ VC retrieved from NCP: ${objectKey}`);
    return decrypted;  // VC JWT
  }

  /**
   * VC 삭제 (소유권 이전 시)
   */
  async deleteCredential(
    petDID: string,
    guardianAddress: string,
    credentialType: 'identity' | 'guardianship' | 'biometric'
  ): Promise<void> {
    
    const objectKey = `credentials/${guardianAddress}/${petDID}-${credentialType}.jwt`;
    
    await this.s3Client.send(new DeleteObjectCommand({
      Bucket: this.bucketName,
      Key: objectKey
    }));
    
    console.log(`🗑️ VC deleted from NCP: ${objectKey}`);
  }

  /**
   * Guardian의 모든 VC 목록 조회
   */
  async listCredentials(guardianAddress: string): Promise<string[]> {
    const { ListObjectsV2Command } = await import('@aws-sdk/client-s3');
    
    const response = await this.s3Client.send(new ListObjectsV2Command({
      Bucket: this.bucketName,
      Prefix: `credentials/${guardianAddress}/`
    }));
    
    return response.Contents?.map(obj => obj.Key!) || [];
  }

  /**
   * 공개 메타데이터 저장 (비암호화)
   */
  async savePublicMetadata(
    petDID: string,
    metadata: {
      name?: string;
      species: string;
      profileImage?: string;
      emergencyContact: string;
      emergencyMessage?: string;
    }
  ): Promise<void> {
    
    const objectKey = `public-metadata/${petDID}/profile.json`;
    
    await this.s3Client.send(new PutObjectCommand({
      Bucket: this.bucketName,
      Key: objectKey,
      Body: JSON.stringify(metadata, null, 2),
      ContentType: 'application/json',
      ACL: 'public-read'  // 공개 읽기 허용
    }));
    
    console.log(`✅ Public metadata saved: ${objectKey}`);
  }

  /**
   * 공개 메타데이터 조회
   */
  async getPublicMetadata(petDID: string): Promise<any> {
    const objectKey = `public-metadata/${petDID}/profile.json`;
    
    const response = await this.s3Client.send(new GetObjectCommand({
      Bucket: this.bucketName,
      Key: objectKey
    }));
    
    const bodyString = await response.Body!.transformToString();
    return JSON.parse(bodyString);
  }
}

// 사용 예시
async function example() {
  const storage = new NCPCredentialStorage();
  const wallet = new ethers.Wallet(process.env.GUARDIAN_PRIVATE_KEY!);
  const guardianAddress = await wallet.getAddress();
  
  // VC 저장
  await storage.saveCredential(
    petIdentityVC,
    'did:ethr:besu:0xabc123...',
    guardianAddress,
    'identity',
    wallet
  );
  
  // VC 조회
  const retrievedVC = await storage.getCredential(
    'did:ethr:besu:0xabc123...',
    guardianAddress,
    'identity',
    wallet
  );
  
  // 공개 메타데이터 저장
  await storage.savePublicMetadata(
    'did:ethr:besu:0xabc123...',
    {
      name: 'Max',
      species: 'Golden Retriever',
      emergencyContact: '010-1234-5678',
      emergencyMessage: 'Please contact owner if found'
    }
  );
}
```

### 보안 고려사항

1. **키 유도 방식**
   - Guardian의 지갑 서명을 entropy로 사용
   - PBKDF2로 100,000회 반복 (OWASP 권장)
   - Salt로 Guardian 주소 사용 (deterministic)

2. **암호화 알고리즘**
   - AES-256-GCM (Galois/Counter Mode)
   - Authenticated Encryption (무결성 보장)
   - 랜덤 IV (Initialization Vector) 사용

3. **접근 제어**
   - NCP Bucket Policy로 최소 권한 부여
   - Guardian만 자신의 credential 접근 가능
   - 공개 메타데이터는 읽기 전용 공개

4. **백업 및 복구**
   - 정기 백업 (월 1회)
   - Glacier로 아카이빙 (1년 후)
   - Disaster Recovery 계획 수립

---

## 요약

### VC 생명주기

```
1. 생성: Guardian Dapp에서 JWT 형식으로 생성
2. 암호화: Guardian 지갑 기반 키로 AES-256-GCM 암호화
3. 저장: NCP Object Storage (Primary) + IndexedDB (Cache)
4. 해시 등록: Smart Contract Credential Registry
5. 사용: VP에 포함하여 검증자에게 제시
6. 검증: JWT 검증 + 온체인 해시 확인
7. 폐기: 소유권 이전 시 새 VC 발급, 기존 VC 삭제
```

### VP 생명주기

```
1. 생성 시점: 검증 필요 시 (소유권 이전, 중요 작업 등)
2. 구성 요소: 
   - Long-lived VC (Pet Identity, Guardianship)
   - Short-lived VC (Biometric Verification, 24h)
3. 수명: 5분 (단기)
4. 저장: 절대 저장하지 않음 (메모리에서만 존재)
5. 전송: 검증자에게 한 번만 전송
6. 검증 후: 폐기
```

### 데이터 흐름

```
생체 데이터:
비문 이미지 → Model Server (feature) → PostgreSQL
                ↓
           Feature Hash → Smart Contract
                ↓
           VC 생성 → NCP (암호화) + IndexedDB (캐시)
                ↓
           VC Hash → Smart Contract Registry
                ↓
           VP 생성 (검증 시) → Verifier → 폐기
```
