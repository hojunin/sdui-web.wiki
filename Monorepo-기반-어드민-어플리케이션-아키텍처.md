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

각 어플리케이션은 어플리케이션은 독립적으로 실행가능한 제품이며 개별 도메인을 갖습니다. 
- features에서 제공하는 컴포넌트를 조합하여 구성됩니다. 스타일을 위해 컨테이너 정도는 직접 정의할 수 있습니다. 

### 주요 책임
- 전역 상태 관리
- 환경 변수 관리
- 글로벌 스타일 관리
- 라우팅 설정
- features 레이어에 의존성 주입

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
2. [React 컴포넌트 설계 원칙](https://react.dev/learn/thinking-in-react) 준수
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
- 어떤 apps, features에서 사용되어도 종속성이 없고 문제 없는 모듈들이 위치한다. 
- 
- api 모듈같이 도메인에 종속되며 부수효과를 일으키는 모듈도 존재할 수 있으며, 이는 예외로 둔다.

### 패키지 종류
- @musinsa/package-date: 날짜 관련 유틸리티
- @musinsa/package-design-system: UI 컴포넌트
- @musinsa/package-state-machine: 상태 관리
- @musinsa/package-query: API 통신
- ...

### 예시 코드

```typescript
// date 패키지 구현 부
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

### 코어 라이브러리 (React(Vite), Next.js(app router))

필요에 따라 순수 React 프로젝트를 Vite로 세팅하거나 Sever 기반 메타 프레임워크인 Next.js의 app router 버전을 활용합니다.

### 상태 관리 (Jotai)
지역 상태는 Context API를, 전역 상태는 Jotai를 사용합니다. 

```tsx
// 사용 예시
import { useAtom } from 'jotai';
import { userAtom } from '@musinsa/package-state-machine';

function Component() {
  const [user, setUser] = useAtom(userAtom);
}
```

### 스타일링
- 기본: TailwindCSS
- 디자인 시스템 컴포넌트: Ant Design - 인터페이스는 [공식 홈페이지](https://ant.design/components/overview)참고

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
- TODO

### 스토리북
- 모든 UI 컴포넌트는 스토리북 문서화가 필요합니다.
- apps/storybook에서 관리됩니다.
