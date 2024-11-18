## 개요

이 문서는 Alba Form 애플리케이션의 API 명세를 설명합니다.

- **버전**: 1.0.0
- **설명**: 알바 구인구직 서비스 API
- **Swagger URL**: https://fe-project-albaform.vercel.app/docs

## 인증

API는 JWT(JSON Web Token) 기반의 Bearer 인증을 사용합니다.

```typescript
Authorization: Bearer<access_token>;
```

## API 엔드포인트

### Auth (인증)

#### 회원가입

- **POST** [/{teamId}/auth/sign-up](https://fe-project-albaform.vercel.app/docs/#/Auth/SignUp)
- **설명**: 새로운 사용자 계정을 생성합니다.
- **Request Body**:
  ```typescript
  {
    email: string;          // example@email.com
    password: string;       // 최소 8자, 영문/숫자/특수문자(!@#$%^&*) 조합
    name: string;           // 이름
    nickname?: string;      // 닉네임
    role: "OWNER" | "APPLICANT"; // 사장님/지원자 구분
    storeName?: string;     // 가게 이름 (사장님인 경우)
    storePhoneNumber?: string; // 가게 전화번호 (사장님인 경우)
    phoneNumber?: string;   // 연락처
    location?: string;      // 위치
  }
  ```
- **Response**:
  ```typescript
  {
    accessToken: string;
    refreshToken: string;
    user: {
      id: number;
      email: string;
      name: string;
      nickname: string | null;
      role: "OWNER" | "APPLICANT";
      storeName: string | null;
      storePhoneNumber: string | null;
      phoneNumber: string | null;
      location: string | null;
      imageUrl: string | null;
    }
  }
  ```

#### 로그인

- **POST** [/{teamId}/auth/sign-in](https://fe-project-albaform.vercel.app/docs/#/Auth/SignIn)
- **설명**: 사용자 로그인을 처리합니다.
- **Request Body**:
  ```typescript
  {
    email: string;
    password: string;
  }
  ```
- **Response**: 회원가입 응답과 동일

#### 토큰 갱신

- **POST** [/{teamId}/auth/refresh](https://fe-project-albaform.vercel.app/docs/#/Auth/RefreshToken)
- **설명**: 리프레시 토큰을 사용하여 새로운 액세스 토큰을 발급받습니다.
- **Request Body**:
  ```typescript
  {
    refreshToken: string;
  }
  ```
- **Response**:
  ```typescript
  {
    accessToken: string;
  }
  ```

### User (사용자)

#### 내 정보 조회

- **GET** [/{teamId}/users/me](https://fe-project-albaform.vercel.app/docs/#/User/Me)
- **설명**: 현재 로그인한 사용자의 정보를 조회합니다.
- **인증**: Bearer 토큰 필요
- **Response**:
  ```typescript
  {
    id: number;
    email: string;
    nickname: string | null;
    name: string;
    image: string | null;
    teamId: string;
    role: "OWNER" | "APPLICANT";
    storeName: string | null;
    storePhoneNumber: string | null;
    phoneNumber: string | null;
    location: string | null;
    createdAt: string;
    updatedAt: string;
  }
  ```

#### 내 정보 수정

- **PATCH** [/{teamId}/users/me](https://fe-project-albaform.vercel.app/docs/#/User/UpdateMe)
- **설명**: 현재 로그인한 사용자의 정보를 수정합니다.
- **인증**: Bearer 토큰 필요
- **Request Body**:
  ```typescript
  {
    name?: string;
    nickname?: string;
    location?: string;
    phoneNumber?: string;
    storePhoneNumber?: string;
    storeName?: string;
    imageUrl?: string;
  }
  ```
- **Response**: User 객체

#### 비밀번호 변경

- **PATCH** [/{teamId}/users/me/password](https://fe-project-albaform.vercel.app/docs/#/User/UpdatePassword)
- **설명**: 사용자의 비밀번호를 변경합니다.
- **인증**: Bearer 토큰 필요
- **Request Body**:
  ```typescript
  {
    currentPassword: string;
    newPassword: string;
  }
  ```

#### 내가 생성한 알바폼 목록 조회

- **GET** [/{teamId}/users/me/forms](https://fe-project-albaform.vercel.app/docs/#/User/GetMyForms)
- **설명**: 내가 생성한 알바폼 목록을 조회합니다.
- **인증**: Bearer 토큰 필요
- **Query Parameters**:
  ```typescript
  {
    cursor?: number;
    limit: number;
    orderBy?: "mostRecent" | "highestWage" | "mostApplied" | "mostScrapped";
    keyword?: string;
    isPublic?: boolean;
    isRecruiting?: boolean;
  }
  ```
- **Response**:
  ```typescript
  {
    nextCursor: number | null;
    data: Array<{
      id: number;
      name: string;
      imageUrls: string[];
      recruitmentStartDate: string;
      recruitmentEndDate: string;
      applyCount: number;
      scrapCount: number;
      isPublic: boolean;
      createdAt: string;
      updatedAt: string;
    }>;
  }
  ```

#### 내가 지원한 알바폼 목록 조회

- **GET** [/{teamId}/users/me/applications](https://fe-project-albaform.vercel.app/docs/#/User/GetMyApplications)
- **설명**: 내가 지원한 알바폼 목록을 조회합니다.
- **인증**: Bearer 토큰 필요
- **Query Parameters**:
  ```typescript
  {
    cursor?: number;
    limit: number;
    status?: "REJECTED" | "INTERVIEW_PENDING" | "INTERVIEW_COMPLETED" | "HIRED";
    keyword?: string;
  }
  ```
- **Response**:
  ```typescript
  {
    nextCursor: number | null;
    data: Array<{
      id: number;
      resumeName: string;
      resumeId: number;
      status: "REJECTED" | "INTERVIEW_PENDING" | "INTERVIEW_COMPLETED" | "HIRED";
      createdAt: string;
      updatedAt: string;
      form: {
        id: number;
        title: string;
        description: string;
        recruitmentStartDate: string;
        recruitmentEndDate: string;
        owner: {
          id: number;
          storeName: string | null;
          imageUrl: string | null;
        };
      };
    }>;
  }
  ```

#### 내가 스크랩한 알바폼 목록 조회

- **GET** [/{teamId}/users/me/scrap](https://fe-project-albaform.vercel.app/docs/#/User/GetMyScrappedForms)
- **설명**: 내가 스크랩한 알바폼 목록을 조회합니다.
- **인증**: Bearer 토큰 필요
- **Query Parameters**:
  ```typescript
  {
    cursor?: number;
    limit: number;
    orderBy?: "mostRecent" | "highestWage" | "mostApplied" | "mostScrapped";
    isPublic?: boolean;
    isRecruiting?: boolean;
  }
  ```
- **Response**:
  ```typescript
  {
    nextCursor: number | null;
    data: Array<{
      id: number;
      name: string;
      imageUrls: string[];
      recruitmentStartDate: string;
      recruitmentEndDate: string;
      applyCount: number;
      scrapCount: number;
      isPublic: boolean;
      createdAt: string;
      updatedAt: string;
    }>;
  }
  ```

### Form (알바 공고)

#### 알바 공고 목록 조회

- **GET** [/{teamId}/forms](https://fe-project-albaform.vercel.app/docs/#/Form/ListForms)
- **설명**: 알바 공고 목록을 조회합니다.
- **Query Parameters**:
  ```typescript
  {
    cursor?: number;
    limit: number;
    orderBy?: "mostRecent" | "highestWage" | "mostApplied" | "mostScrapped";
    keyword?: string;
    isRecruiting?: boolean;
  }
  ```
- **Response**:
  ```typescript
  {
    nextCursor: number | null;
    data: Array<{
      id: number;
      title: string;
      imageUrls: string[];
      recruitmentStartDate: string;
      recruitmentEndDate: string;
      applyCount: number;
      scrapCount: number;
      isPublic: boolean;
      createdAt: string;
      updatedAt: string;
    }>;
  }
  ```

#### 알바 공고 등록

- **POST** [/{teamId}/forms](https://fe-project-albaform.vercel.app/docs/#/Form/CreateForm)
- **설명**: 새로운 알바 공고를 등록합니다.
- **인증**: Bearer 토큰 필요
- **Request Body**:
  ```typescript
  {
    title: string;
    description: string;
    location: string;
    imageUrls: string[];
    recruitmentStartDate: string;  // ISO 8601
    recruitmentEndDate: string;    // ISO 8601
    workStartDate: string;         // ISO 8601
    workEndDate: string;           // ISO 8601
    workStartTime: string;
    workEndTime: string;
    workDays: string[];
    isNegotiableWorkDays: boolean;
    hourlyWage: number;
    isPublic: boolean;
    numberOfPositions: number;
    gender: string;
    education: string;
    age: string;
    preferred: string;
  }
  ```

#### 알바 공고 상세 조회

- **GET** [/{teamId}/forms/{formId}](https://fe-project-albaform.vercel.app/docs/#/Form/GetForm)
- **설명**: 특정 알바 공고의 상세 정보를 조회합니다.
- **인증**: Bearer 토큰 필요
- **Response**:
  ```typescript
  {
    id: number;
    title: string;
    description: string;
    location: string;
    imageUrls: string[];
    recruitmentStartDate: string;
    recruitmentEndDate: string;
    workStartDate: string;
    workEndDate: string;
    workStartTime: string;
    workEndTime: string;
    workDays: string[];
    isNegotiableWorkDays: boolean;
    hourlyWage: number;
    isPublic: boolean;
    numberOfPositions: number;
    gender: string;
    education: string;
    age: string;
    preferred: string;
    ownerId: number;
    scrapCount: number;
    applyCount: number;
    isScrapped: boolean;
    phoneNumber: string | null;
    storePhoneNumber: string | null;
    storeName: string | null;
    createdAt: string;
    updatedAt: string;
  }
  ```

#### 알바 공고 수정

- **PATCH** [/{teamId}/forms/{formId}](https://fe-project-albaform.vercel.app/docs/#/Form/UpdateForm)
- **설명**: 알바 공고를 수정합니다.
- **인증**: Bearer 토큰 필요
- **Request Body**:
  ```typescript
    {
      title: string;
      description: string;
      location: string;
      imageUrls: string[];
      recruitmentStartDate: string;  // ISO 8601
      recruitmentEndDate: string;    // ISO 8601
      workStartDate: string;         // ISO 8601
      workEndDate: string;           // ISO 8601
      workStartTime: string;
      workEndTime: string;
      workDays: string[];
      isNegotiableWorkDays: boolean;
      hourlyWage: number;
      isPublic: boolean;
      numberOfPositions: number;
      gender: string;
      education: string;
      age: string;
      preferred: string;
    }
  ```

#### 알바 공고 삭제

- **DELETE** [/{teamId}/forms/{formId}](https://fe-project-albaform.vercel.app/docs/#/Form/DeleteForm)
- **설명**: 알바 공고를 삭제합니다.
- **인증**: Bearer 토큰 필요
- **Response**: 204 No Content

#### 알바 공고 스크랩

- **POST** [/{teamId}/forms/{formId}/scrap](https://fe-project-albaform.vercel.app/docs/#/Form/Scrap)
- **설명**: 알바 공고를 스크랩합니다.
- **인증**: Bearer 토큰 필요
- **Response**: FormDetailType

#### 알바 공고 스크랩 취소

- **DELETE** [/{teamId}/forms/{formId}/scrap](https://fe-project-albaform.vercel.app/docs/#/Form/UnScrap)
- **설명**: 알바 공고 스크랩을 취소합니다.
- **인증**: Bearer 토큰 필요
- **Response**: FormDetailType

### Application (지원)

#### 지원하기

- **POST** [/{teamId}/forms/{formId}/applications](https://fe-project-albaform.vercel.app/docs/#/Application/CreateApplication)
- **설명**: 알바 공고에 지원합니다.
- **인증**: Bearer 토큰 필요
- **Request Body**:
  ```typescript
  {
    name: string;
    phoneNumber: string;
    experienceMonths: number;
    resumeId: number;
    resumeName: string;
    introduction: string;
    password: string;
  }
  ```
- **Response**:
  ```typescript
  {
    id: number;
    name: string;
    phoneNumber: string;
    experienceMonths: number;
    resumeId: number;
    resumeName: string;
    introduction: string;
    status: "REJECTED" | "INTERVIEW_PENDING" | "INTERVIEW_COMPLETED" | "HIRED";
    applicantId: number | null;
    createdAt: string;
    updatedAt: string;
  }
  ```

#### 지원 현황 조회

- **GET** [/{teamId}/forms/{formId}/applications](https://fe-project-albaform.vercel.app/docs/#/Application/ListApplications)
- **설명**: 알바 공고의 지원 현황을 조회합니다. 사장님만 조회할 수 있습니다.
- **인증**: Bearer 토큰 필요 (사장님 권한)
- **Path Parameters**:
  - teamId: string (팀 식별자)
  - formId: number (알바 공고 ID)
- **Query Parameters**:
  ```typescript
  {
    cursor?: number;
    limit: number;
    orderByExperience?: "asc" | "desc";
    orderByStatus?: "asc" | "desc";
  }
  ```
- **Response**:
  ```typescript
  {
    nextCursor: number | null;
    data: Array<{
      id: number;
      name: string;
      phoneNumber: string;
      experienceMonths: number;
      resumeId: number;
      resumeName: string;
      introduction: string;
      status: "REJECTED" | "INTERVIEW_PENDING" | "INTERVIEW_COMPLETED" | "HIRED";
      applicantId: number | null;
      createdAt: string;
      updatedAt: string;
    }>;
  }
  ```

#### 지원 상태 수정

- **PATCH** [/{teamId}/applications/{applicationId}](https://fe-project-albaform.vercel.app/docs/#/Application/UpdateApplication)
- **설명**: 지원 상태를 수정합니다. 사장님만 수정할 수 있습니다.
- **인증**: Bearer 토큰 필요 (사장님 권한)
- **Request Body**:
  ```typescript
  {
    status: "REJECTED" | "INTERVIEW_PENDING" | "INTERVIEW_COMPLETED" | "HIRED";
  }
  ```
- **Response**:
  ```typescript
  {
    id: number;
    name: string;
    phoneNumber: string;
    experienceMonths: number;
    resumeId: number;
    resumeName: string;
    introduction: string;
    status: "REJECTED" | "INTERVIEW_PENDING" | "INTERVIEW_COMPLETED" | "HIRED";
    applicantId: number | null;
    createdAt: string;
    updatedAt: string;
  }
  ```

#### 지원 상세 조회

- **GET** [/{teamId}/applications/{applicationId}](https://fe-project-albaform.vercel.app/docs/#/Application/RetrieveApplication)
- **설명**: 지원 상세 정보를 조회합니다.
- **인증**: Bearer 토큰 필요
- **Response**:
  ```typescript
  {
    id: number;
    name: string;
    phoneNumber: string;
    experienceMonths: number;
    resumeId: number;
    resumeName: string;
    introduction: string;
    status: "REJECTED" | "INTERVIEW_PENDING" | "INTERVIEW_COMPLETED" | "HIRED";
    applicantId: number | null;
    createdAt: string;
    updatedAt: string;
  } | null
  ```

#### 회원의 내 지원 내역 조회

- **GET** [/{teamId}/forms/{formId}/my-application](https://fe-project-albaform.vercel.app/docs/#/Application/GetMyApplicationByForm)
- **설명**: 회원이 특정 알바폼에 지원한 내역을 조회합니다.
- **인증**: Bearer 토큰 필요
- **Response**:
  ```typescript
  {
    id: number;
    name: string;
    phoneNumber: string;
    experienceMonths: number;
    resumeId: number;
    resumeName: string;
    introduction: string;
    status: "REJECTED" | "INTERVIEW_PENDING" | "INTERVIEW_COMPLETED" | "HIRED";
    applicantId: number | null;
    createdAt: string;
    updatedAt: string;
  } | {}
  ```

#### 비회원의 내 지원 내역 조회

- **POST** [/{teamId}/forms/{formId}/my-application/verify](https://fe-project-albaform.vercel.app/docs/#/Application/GetMyApplication)
- **설명**: 비회원이 특정 알바폼에 지원한 내역을 조회합니다.
- **Request Body**:
  ```typescript
  {
    name: string;
    phoneNumber: string;
    password: string;
  }
  ```
- **Response**: Application | null

#### 이력서 다운로드

- **GET** [/{teamId}/{resumeId}/download](https://fe-project-albaform.vercel.app/docs/#/File/DownloadResume)
- **설명**: 지원자가 업로드한 이력서를 다운로드합니다.
- **인증**: Bearer 토큰 필요
- **Response**: ReadableStream (파일 다운로드)

### File (파일)

#### 이미지 업로드

- **POST** [/{teamId}/images/upload](https://fe-project-albaform.vercel.app/docs/#/File/ImageUpload)
- **설명**: 이미지를 업로드합니다.
  - 허용된 파일 형식: jpg, jpeg, png, gif
  - 최대 파일 크기: 5MB
- **인증**: Bearer 토큰 필요
- **Request Body**: multipart/form-data
  ```typescript
  {
    image: File;
  }
  ```
- **Response**:
  ```typescript
  {
    url: string;
  }
  ```

#### 이력서 업로드

- **POST** [/{teamId}/resume/upload](https://fe-project-albaform.vercel.app/docs/#/File/ResumeUpload)
- **설명**: 이력서 파일을 업로드합니다. 지원할 때 사용할 이력서를 미리 업로드합니다.
  - 허용된 파일 형식: PDF
  - 최대 파일 크기: 10MB
- **Request Body**: multipart/form-data
  ```typescript
  {
    file: File; // PDF 파일만 허용
  }
  ```
- **Response**:
  ```typescript
  {
    resumeId: number;
    resumeName: string;
  }
  ```

## 에러 응답

### HTTP 상태 코드

- 400 Bad Request: 잘못된 요청
- 401 Unauthorized: 인증 실패
- 403 Forbidden: 권한 없음
- 404 Not Found: 리소스를 찾을 수 없음

### 에러 응답 예시

```typescript
{
  "message": "에러 메시지"
}
```

### OAuth (간편 로그인)

#### OAuth 앱 등록/수정

- **POST** [/{teamId}/oauth/apps](https://fe-project-albaform.vercel.app/docs/#/Oauth/UpsertOauthApp)
- **설명**:
  간편 로그인 App 등록/수정
  Google, Kakao 간편 로그인을 위한 App을 등록하거나 수정합니다.
  이미 등록된 앱이 있을 경우 덮어씌워집니다.

  - Google
    - appKey: "클라이언트 id"
    - appSecret: 필요하지 않음
    - 필수 OAuth 스코프: email, profile
  - Kakao
    - appKey: "REST API 키"
    - appSecret: 필요하지 않음
    - 필수 동의 항목: 닉네임, 이메일

  실습을 위해 발급받은 키를 등록해주세요.

  > ⚠️ 주의:
  >
  > - 실제 서비스에서 사용하는 키를 등록하면 안됩니다.
  > - 팀당 하나의 앱만 등록할 수 있습니다.
  > - 등록된 앱 정보는 팀의 모든 사용자가 공유합니다.

- **Request Body**:
  ```typescript
  {
    provider: "google" | "kakao";
    appKey: string; // Google: 클라이언트 ID, Kakao: REST API 키
  }
  ```
- **Response**:
  ```typescript
  {
    id: number;
    teamId: string;
    provider: "google" | "kakao";
    appKey: string;
    appSecret: string | null;
    createdAt: string;
    updatedAt: string;
  }
  ```

#### OAuth 회원가입

- **POST** [/{teamId}/oauth/sign-up/{provider}](https://fe-project-albaform.vercel.app/docs/#/Oauth/SignUpOauth)
- **설명**: OAuth를 통한 회원가입을 처리합니다.
- **Path Parameters**:
  - provider: "google" | "kakao"
- **Request Body**:
  ```typescript
  {
    token: string;      // OAuth 인증 토큰
    redirectUri?: string; // Kakao의 경우 필수
    role: "OWNER" | "APPLICANT";
    name: string;
    nickname?: string;
    storeName?: string;
    storePhoneNumber?: string;
    phoneNumber?: string;
    location?: string;
  }
  ```
- **Response**: 회원가입 응답과 동일

#### OAuth 로그인

- **POST** [/{teamId}/oauth/sign-in/{provider}](https://fe-project-albaform.vercel.app/docs/#/Oauth/SignInOauth)
- **설명**: OAuth를 통한 로그인을 처리합니다. 미가입 시 자동 가입되지 않습니다.
- **Path Parameters**:
  - provider: "google" | "kakao"
- **Request Body**:
  ```typescript
  {
    token: string;      // OAuth 인증 토큰
    redirectUri?: string; // Kakao의 경우 필수
  }
  ```
- **Response**: 회원가입 응답과 동일
