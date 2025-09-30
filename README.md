sequenceDiagram
    participant G as Guardian Dapp
    participant M as Model Server
    participant N as NCP Storage
    participant C as Smart Contract
    
    Note over G: 1. 펫 등록 시작
    G->>G: Guardian 지갑 연결
    G->>G: 비문 1-2장 촬영
    
    Note over M: 2. 생체 인증 처리
    G->>M: POST /extract-features<br/>{noseprints: File[]}
    M->>M: ResNet 모델<br/>feature extraction
    M->>M: Feature vectors 저장<br/>(PostgreSQL)
    M-->>G: {featureVector, vectorId}
    
    Note over G: 3. DID 생성
    G->>G: featureHash = keccak256(vector)
    G->>G: biometricAddress = derive(hash)
    G->>G: petDID = "did:ethr:besu:0x..."
    
    Note over C: 4. 온체인 등록
    G->>C: registerPetDID(<br/>  petDID,<br/>  featureHash,<br/>  vectorId,<br/>  species<br/>)
    C->>C: DIDDocument 생성<br/>BiometricData 저장
    C-->>G: txHash, petDID
    
    Note over G: 5. VC 생성 (JWT)
    G->>G: petIdentityVC = createJWT({<br/>  iss: petDID,<br/>  sub: petDID,<br/>  vc: {...}<br/>})
    G->>G: guardianshipVC = createJWT({<br/>  iss: guardianDID,<br/>  sub: petDID,<br/>  ...<br/>})
    
    Note over N: 6. VC 저장 (NCP)
    G->>N: PUT /credentials/{guardianAddr}/<br/>{petDID}-identity.jwt<br/>(AES-256 encrypted)
    N-->>G: 200 OK
    
    G->>N: PUT /credentials/{guardianAddr}/<br/>{petDID}-guardianship.jwt
    N-->>G: 200 OK
    
    Note over C: 7. VC 해시 등록
    G->>C: registerCredential(<br/>  keccak256(identityVC),<br/>  "PetIdentity",<br/>  biometricAddress<br/>)
    C-->>G: credential registered
    
    Note over G: 8. 로컬 캐시 저장
    G->>G: IndexedDB.put(petDID, VCs)
    
    G-->>G: ✅ 등록 완료
