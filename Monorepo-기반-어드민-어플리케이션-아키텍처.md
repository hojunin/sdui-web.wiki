# Monorepo 기반 어드민 어플리케이션 아키텍처

## 목차
1. [전체 구조](#전체-구조)
2. [어플리케이션 (apps)](#어플리케이션-apps)
3. [기능 컴포넌트 (features)](#기능-컴포넌트-features)
4. [공통 패키지 (packages)](#공통-패키지-packages)
5. [기술 스택](#기술-스택)
6. [테스트 전략](#테스트-전략)

## 전체 구조

프로젝트는 모노레포 구조를 채택하여 코드의 재사용성과 관리 효율성을 높입니다.

<antArtifact identifier="architecture-diagram" type="application/vnd.ant.mermaid" title="모노레포 구조도">
```mermaid
graph TD
    A[src] --> B[apps]
    A --> C[features]
    A --> D[packages]
    
    B --> B1[독립 실행 가능한 어플리케이션]
    B1 --> B2[환경변수/글로벌 스타일/컨텍스트 관리]
    
    C --> C1[도메인 단위 기능 컴포넌트]
    C1 --> C2[페이지 단위 컴포넌트]
    
    D --> D1[유틸리티 모듈]
    D --> D2[디자인 시스템]
    D --> D3[상태관리]
    D --> D4[API 모듈]
```

## 어플리케이션 (apps)

각 어플리케이션은 독립적인 도메인을 가지며, features에서 제공하는 컴포넌트를 조합하여 구성됩니다.

### 주요 책임
- 전역 상태 관리
- 환경 변수 관리
- 글로벌 스타일 관리
- 라우팅 설정

### 예시 코드

```typescript
// apps/admin/src/app/page.tsx
import { UserManagementFeature } from '@features/user-management';
import { GlobalProvider } from './providers/GlobalProvider';

export default function AdminPage() {
  return (
    <GlobalProvider>
      <div className="container mx-auto p-4">
        <UserManagementFeature 
          onUserUpdate={(user) => updateGlobalUserState(user)}
        />
      </div>
    </GlobalProvider>
  );
}
```

## 기능 컴포넌트 (features)

도메인 로직을 캡슐화한 독립적인 컴포넌트 모음입니다.

### 컴포넌트 설계 원칙
1. 전역 상태 의존성 최소화 (props로 주입)
2. React 컴포넌트 설계 원칙 준수
3. 서버/클라이언트 컴포넌트 분리

### 예시 코드

```typescript
// features/user-management/components/UserList.tsx
'use client';

import { Table } from '@musinsa/design-system';
import { useUsers } from '@musinsa/query';

interface Props {
  onUserSelect: (userId: string) => void;
}

export function UserList({ onUserSelect }: Props) {
  const { data: users } = useUsers();
  
  return (
    <Table 
      data={users}
      onRow={(record) => ({
        onClick: () => onUserSelect(record.id)
      })}
    />
  );
}
```

### 서버/클라이언트 컴포넌트 예시

```typescript
// Server Component
// features/user-management/components/UserProfile.tsx
import { getUser } from '@musinsa/query/server';

export async function UserProfile({ userId }: { userId: string }) {
  const user = await getUser(userId);
  
  return <UserProfileClient user={user} />;
}

// Client Component
// features/user-management/components/UserProfileClient.tsx
'use client';

export function UserProfileClient({ user }: { user: User }) {
  const [isEditing, setIsEditing] = useState(false);
  
  return (
    <div>
      {/* UI 로직 */}
    </div>
  );
}
```

## 공통 패키지 (packages)

재사용 가능한 순수 함수와 유틸리티 모듈을 포함합니다.

### 패키지 종류
- @musinsa/package-date: 날짜 관련 유틸리티
- @musinsa/design-system: UI 컴포넌트
- @musinsa/package-state-machine: 상태 관리
- @musinsa/query: API 통신

### 예시 코드

```typescript
// packages/date/src/index.ts
import dayjs from 'dayjs';

export const formatDate = (date: Date, format: string) => {
  return dayjs(date).format(format);
};

// 사용 예시
import { formatDate } from '@musinsa/package-date';
const formattedDate = formatDate(new Date(), 'YYYY-MM-DD');
```

## 기술 스택

### 상태 관리 (Jotai)
지역 상태는 Context API를, 전역 상태는 Jotai를 사용합니다.

```typescript
// packages/state-machine/src/atoms/userAtom.ts
import { atom } from 'jotai';

export const userAtom = atom({
  id: '',
  name: '',
  role: '',
});

// 사용 예시
import { useAtom } from 'jotai';
import { userAtom } from '@musinsa/package-state-machine';

function Component() {
  const [user, setUser] = useAtom(userAtom);
}
```

### 스타일링
- 기본: TailwindCSS
- 컴포넌트: Ant Design (커스텀 래퍼 사용)

```typescript
// packages/design-system/src/Button.tsx
import { Button as AntButton } from 'antd';
import type { ButtonProps } from 'antd';

export function Button(props: ButtonProps) {
  return <AntButton {...props} className="custom-button" />;
}

// 사용 예시
import { Button } from '@musinsa/design-system';

function Component() {
  return (
    <div className="flex items-center">
      <Button type="primary">확인</Button>
    </div>
  );
}
```

### API 통신
- HTTP 클라이언트: Custom Fetch Wrapper
- 상태 관리: TanStack Query

```typescript
// packages/query/src/fetcher.ts
import { fetcher } from '@musinsa/fetch';

export const createQuery = <T>(url: string) => ({
  queryKey: [url],
  queryFn: () => fetcher<T>(url),
});

// 사용 예시
import { createQuery } from '@musinsa/query';
import { useQuery } from '@tanstack/react-query';

function Component() {
  const { data } = useQuery(createQuery<User>('/api/user'));
}
```

## 테스트 전략

### 패키지 테스트
- packages 폴더 내 모든 모듈은 100% 커버리지를 목표로 합니다.
- 단위 테스트와 통합 테스트를 모두 포함합니다.

### 스토리북
- 모든 UI 컴포넌트는 스토리북 문서화가 필요합니다.
- apps/storybook에서 관리됩니다.
</antArtifact>

이 문서는 모노레포 기반 어드민 어플리케이션의 전체 아키텍처를 설명합니다. 추가적으로 보완이 필요한 부분이 있다면 말씀해 주세요.

특히 다음 사항들에 대해 더 자세한 설명이 필요하다면 알려주세요:
1. features 컴포넌트의 의존성 관리 방식
2. 서버/클라이언트 컴포넌트 분리 전략
3. 상태 관리 전략 (Jotai vs Context API)
4. 테스트 전략