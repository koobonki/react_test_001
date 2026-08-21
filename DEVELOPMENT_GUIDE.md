# 개발 가이드

> 대상 프로젝트: Spring Boot 3 + React + AG Grid 데모
> 최종 수정일: 2026-08-21

이 문서는 프로젝트에 새 기능을 추가하거나 기존 기능을 수정하는 개발자를 위한 상세 가이드입니다. 저장소의 현재 코드 구조를 기준으로 프론트엔드, 백엔드, API, Form 처리 흐름을 함께 설명합니다.

## 목차

1. [문서개요](#문서개요)
2. [기술스택](#기술스택)
3. [프로젝트 실행 방법](#프로젝트-실행-방법)
4. [폴더 구조](#폴더-구조)
5. [코드 작성 규칙](#코드-작성-규칙)
6. [API 연동 가이드](#api-연동-가이드)
7. [Form 처리 가이드](#form-처리-가이드)

---

## 문서개요

### 목적

이 프로젝트는 로컬 개발 및 테스트를 위한 풀스택 샘플 애플리케이션입니다. 백엔드는 Spring Boot REST API를 제공하고, 프론트엔드는 React/Vite 기반 화면에서 API를 호출해 상품, 품목, 자재 데이터를 조회하고 수정합니다.

이 문서는 다음 작업을 할 때 기준으로 사용합니다.

- 새 화면, 컴포넌트, Hook, API 모듈을 추가할 때
- Spring Controller, Entity, Repository를 확장할 때
- 상품/품목/자재 Form 처리 방식을 맞출 때
- 로컬에서 백엔드와 프론트엔드를 실행하고 API 연동을 확인할 때
- AG Grid, MegaMenu, React Router 기반 화면 흐름을 이해할 때

### 프로젝트 핵심 흐름

```text
Browser
  -> React Router 화면
  -> Custom Hook
  -> frontend/src/api.ts
  -> Vite dev server /api proxy
  -> Spring Boot Controller
  -> Spring Data JPA Repository
  -> H2 file DB
```

### 주요 업무 도메인

| 도메인 | 설명 | 대표 화면 | 대표 API |
| --- | --- | --- | --- |
| 상품(Product) | 상품 카드, 카테고리, 가격, 재고 관리 | `/products` | `/api/products` |
| 품목(ProductModel) | 상품 하위 SKU/모델 관리 | `/products`, `/products/:productId/models/:modelId` | `/api/products/{productId}/models` |
| 자재(Material) | 자재 그룹, 자재명, 구분, 단위, 위치, 재고 관리 | `/materials` | `/api/materials` |
| 도움말/가이드 | 실행 방법 및 구조 안내 | `/guide` | 없음 |

---

## 기술스택

### Frontend

| 항목 | 사용 기술 | 설명 |
| --- | --- | --- |
| 런타임/패키지 | Node.js 18+, npm | Vite 개발 서버와 빌드 실행 |
| UI 라이브러리 | React 18 | 함수형 컴포넌트와 Hook 중심 |
| 언어 | TypeScript 5 | API 타입, Form 타입, 컴포넌트 Props 타입 정의 |
| 번들러/개발 서버 | Vite 5 | `localhost:5173`, `/api` 프록시 |
| 라우팅 | react-router-dom | `BrowserRouter`, 중첩 Route, 상세 페이지 이동 |
| Grid | AG Grid | 품목 목록, 자재 목록 표시 |
| 스타일 | CSS | `frontend/src/index.css` 중심 |

### Backend

| 항목 | 사용 기술 | 설명 |
| --- | --- | --- |
| 런타임 | Java 17+ | Spring Boot 3 실행 기준 |
| 프레임워크 | Spring Boot 3.2.5 | REST API, 설정, 애플리케이션 부트스트랩 |
| 빌드 | Gradle | `backend/gradlew` 또는 `backend/gradlew.bat` |
| Web | Spring Web | `@RestController`, `@RequestMapping` |
| ORM | Spring Data JPA, Hibernate | Entity와 Repository 기반 CRUD |
| DB | H2 file DB | `backend/data/demo-db.mv.db` |
| 설정 | YAML | `backend/src/main/resources/application.yml` |

### 개발 인프라

| 항목 | 파일 | 설명 |
| --- | --- | --- |
| Vite proxy | `frontend/vite.config.ts` | `/api` 요청을 `http://localhost:8081`로 전달 |
| CORS | `backend/src/main/java/com/example/demo/config/WebConfig.java` | `http://localhost:5173`에서 `/api/**` 호출 허용 |
| DB 설정 | `backend/src/main/resources/application.yml` | H2 파일 DB, JPA, 서버 포트 설정 |
| Docker | `docker-compose.yml` | Postgres 서비스 정의가 있으나 현재 앱 기본 설정은 H2 사용 |

---

## 프로젝트 실행 방법

### 사전 요구사항

- Java 17 이상
- Node.js 18 이상
- npm
- Git

### 1. 백엔드 실행

Linux/macOS:

```bash
cd backend
./gradlew bootRun
```

Windows:

```bat
cd backend
gradlew.bat bootRun
```

정상 실행 후 확인할 주소:

- Backend API: `http://localhost:8081/api/products`
- H2 Console: `http://localhost:8081/h2-console`

H2 접속 정보:

| 항목 | 값 |
| --- | --- |
| JDBC URL | `jdbc:h2:file:./data/demo-db` |
| User Name | `sa` |
| Password | 비워 둠 |

> `application.yml`의 실제 datasource URL은 `jdbc:h2:file:./data/demo-db;AUTO_SERVER=TRUE;DB_CLOSE_DELAY=-1`입니다. H2 Console에서는 기본 파일 경로인 `jdbc:h2:file:./data/demo-db`로 접속하면 됩니다.

### 2. 프론트엔드 실행

```bash
cd frontend
npm install
npm run dev
```

정상 실행 후 확인할 주소:

- Frontend UI: `http://localhost:5173`
- Vite proxy: 브라우저의 `/api/*` 요청을 Backend `http://localhost:8081/api/*`로 전달

### 3. 빌드 확인

```bash
cd frontend
npm run build
```

프론트엔드 빌드는 TypeScript 컴파일(`tsc`)과 Vite 빌드를 함께 수행합니다. 타입 오류나 컴포넌트 import 오류를 빠르게 확인할 수 있습니다.

백엔드 테스트/빌드 확인:

```bash
cd backend
./gradlew test
```

### 4. 실행 순서 권장

1. Backend를 먼저 실행합니다.
2. Backend 로그에서 `Tomcat started on port 8081` 또는 유사 메시지를 확인합니다.
3. Frontend를 실행합니다.
4. 브라우저에서 `http://localhost:5173` 접속 후 상품/자재 조회가 되는지 확인합니다.

### 5. 자주 발생하는 실행 이슈

| 증상 | 원인 | 확인/해결 |
| --- | --- | --- |
| `Backend에 연결할 수 없습니다.` | Spring Boot 미실행 또는 포트 불일치 | Backend가 8081에서 실행 중인지 확인 |
| 프론트에서 CORS 오류 | Vite proxy를 거치지 않고 직접 호출했거나 origin 불일치 | 프론트 코드는 `/api/...` 상대 경로 사용 |
| H2 DB lock 오류 | 다른 프로세스가 파일 DB 사용 중 | 실행 중인 Backend/H2 Console 종료 후 재시도 |
| `npm run build` 타입 오류 | API 타입과 컴포넌트 타입 불일치 | `frontend/src/api.ts` 타입부터 확인 |

---

## 폴더 구조

```text
.
├── README.md
├── DEVELOPMENT_GUIDE.md
├── docker-compose.yml
├── backend/
│   ├── build.gradle
│   ├── settings.gradle
│   ├── gradlew
│   ├── data/
│   │   └── .gitkeep
│   └── src/main/
│       ├── java/com/example/demo/
│       │   ├── DemoApplication.java
│       │   ├── config/
│       │   │   ├── MaterialDataInitializer.java
│       │   │   ├── ProductModelDataInitializer.java
│       │   │   └── WebConfig.java
│       │   ├── material/
│       │   │   ├── Material.java
│       │   │   ├── MaterialController.java
│       │   │   └── MaterialRepository.java
│       │   └── product/
│       │       ├── Product.java
│       │       ├── ProductController.java
│       │       ├── ProductModel.java
│       │       ├── ProductModelController.java
│       │       ├── ProductModelRepository.java
│       │       └── ProductRepository.java
│       └── resources/
│           ├── application.yml
│           └── db/
│               ├── data-snapshot.json
│               └── data-snapshot.sql
└── frontend/
    ├── package.json
    ├── vite.config.ts
    ├── tsconfig.json
    └── src/
        ├── App.tsx
        ├── api.ts
        ├── main.tsx
        ├── index.css
        ├── components/
        ├── config/
        ├── context/
        ├── hooks/
        ├── layout/
        ├── pages/
        └── utils/
```

### Backend 폴더 책임

| 경로 | 책임 |
| --- | --- |
| `backend/src/main/java/com/example/demo/DemoApplication.java` | Spring Boot 진입점 |
| `backend/src/main/java/com/example/demo/config/` | CORS, 초기 데이터 보정/시드 |
| `backend/src/main/java/com/example/demo/product/` | 상품/품목 Entity, Controller, Repository |
| `backend/src/main/java/com/example/demo/material/` | 자재 Entity, Controller, Repository |
| `backend/src/main/resources/application.yml` | 포트, H2, JPA, SQL init 설정 |
| `backend/src/main/resources/db/` | 데이터 스냅샷 참고 파일 |
| `backend/data/` | H2 파일 DB 저장 위치 |

### Frontend 폴더 책임

| 경로 | 책임 |
| --- | --- |
| `frontend/src/App.tsx` | Router 구성과 전역 Provider 연결 |
| `frontend/src/api.ts` | Backend API 타입, payload 타입, fetch 래퍼, API 객체 |
| `frontend/src/pages/` | 라우트 단위 화면 컴포넌트 |
| `frontend/src/components/` | 재사용 UI 컴포넌트와 AG Grid 래퍼 |
| `frontend/src/hooks/` | API 호출, loading/error, 목록 갱신 상태 관리 |
| `frontend/src/utils/` | Form 초기값, API 데이터 -> Form 데이터 변환 |
| `frontend/src/config/` | 메뉴, 자재 그룹 등 정적 설정 |
| `frontend/src/context/` | MegaMenu와 화면 간 공유 상태 |
| `frontend/src/layout/` | 공통 레이아웃 |
| `frontend/src/index.css` | 전역 스타일 |

### 라우트와 화면 매핑

| URL | 화면 파일 | 설명 |
| --- | --- | --- |
| `/` | `HomePage.tsx` | 메인 화면 |
| `/products` | `ProductManagementPage.tsx` | 상품/품목 CRUD |
| `/products/:productId/models/:modelId` | `ProductModelDetailPage.tsx` | 품목 상세 |
| `/inventory` | `InventoryPage.tsx` | 재고 현황 |
| `/guide` | `GuidePage.tsx` | 프로젝트 가이드 화면 |
| `/materials` | `MaterialWindowPage.tsx` | 자재 조회 새 창 전용 화면 |

---

## 코드 작성 규칙

### 공통 규칙

1. 기존 폴더 책임을 유지합니다.
   - API 호출은 `frontend/src/api.ts`에 모읍니다.
   - API 상태 관리는 `frontend/src/hooks/`에 둡니다.
   - 순수 변환/초기값은 `frontend/src/utils/`에 둡니다.
   - 라우트 화면은 `frontend/src/pages/`에 둡니다.
2. 타입을 먼저 정의하고 구현합니다.
   - Backend JSON 필드와 Frontend interface 필드명을 맞춥니다.
   - POST/PUT payload는 `Omit<..., 'id'>` 패턴을 우선 사용합니다.
3. 화면 컴포넌트에 API 세부 구현을 직접 넣지 않습니다.
   - 화면은 Hook이 반환한 `load`, `create`, `update`, `remove` 등을 호출합니다.
4. 숫자 input은 저장 전 숫자로 변환합니다.
   - 예: `Number(e.target.value)`, `Number(value) || 0`
5. 에러 메시지는 사용자 행동 기준으로 작성합니다.
   - 예: `상품 목록을 불러오지 못했습니다.`, `자재 상세를 불러오지 못했습니다.`
6. 삭제/수정은 선택 ID가 있을 때만 수행합니다.
   - 예: `if (!selectedProductId) return;`

### Frontend TypeScript 규칙

#### 타입 위치

Backend API 응답과 payload 타입은 `frontend/src/api.ts`에 정의합니다.

```ts
export interface Product {
  id?: number;
  name: string;
  menuCode?: string;
  category: string;
  price: number;
  stock: number;
}

export type ProductPayload = Omit<Product, 'id'>;
```

컴포넌트 전용 Props 타입은 해당 컴포넌트 파일에 둡니다.

```ts
type ProductCardGridProps = {
  products: Product[];
  selectedId: number | null;
  loading: boolean;
  onSelect: (product: Product) => void;
};
```

#### import 규칙

- 타입만 가져올 때는 `import type`을 사용합니다.
- API 객체와 타입을 함께 사용할 때는 한 import에서 분리합니다.

```ts
import { productsApi, type Product, type ProductPayload } from '../api';
```

#### Hook 규칙

Custom Hook은 다음 값을 일관되게 반환합니다.

- 데이터: `products`, `models`, `materials`
- 상태: `loading`, `detailLoading`, `error`
- 제어 함수: `setError`, `load`, `getById`, `create`, `update`, `remove`

예시:

```ts
return { products, loading, error, setError, load, getById, create, update, remove };
```

#### 상태 갱신 규칙

객체 Form 상태는 기존 값을 펼친 뒤 변경 필드만 덮어씁니다.

```tsx
onChange={(e) => setProductForm({ ...productForm, name: e.target.value })}
```

연관 필드가 함께 바뀌는 경우 전용 핸들러로 묶습니다.

```ts
const handleDetailGroupCodeChange = (groupCode: string) => {
  const matched = findGroupByCode(groupCode);
  setDetail((prev) => ({
    ...prev,
    groupCode,
    groupName: matched?.groupName ?? '',
  }));
};
```

### Backend Java/Spring 규칙

#### 패키지 구조

도메인별로 Entity, Controller, Repository를 같은 패키지에 둡니다.

```text
product/
  Product.java
  ProductController.java
  ProductRepository.java
```

새 도메인이 추가되면 같은 패턴을 따릅니다.

```text
order/
  Order.java
  OrderController.java
  OrderRepository.java
```

#### Controller 규칙

- 클래스에는 `@RestController`와 `@RequestMapping`을 선언합니다.
- 생성자 주입을 사용합니다.
- 단건 조회 실패 시 `ResponseStatusException(HttpStatus.NOT_FOUND, "...")`를 사용합니다.
- 생성 API는 `@ResponseStatus(HttpStatus.CREATED)`를 지정합니다.
- 삭제 API는 `@ResponseStatus(HttpStatus.NO_CONTENT)`를 지정합니다.
- 생성 시 클라이언트가 보낸 `id`는 무시합니다.

```java
@PostMapping
@ResponseStatus(HttpStatus.CREATED)
public Product create(@RequestBody Product product) {
    product.setId(null);
    return productRepository.save(product);
}
```

#### Entity 규칙

- JPA Entity는 기본 생성자를 반드시 둡니다.
- PK는 `Long id`와 `@GeneratedValue(strategy = GenerationType.IDENTITY)` 패턴을 사용합니다.
- 테이블명은 `@Table(name = "...")`로 명시합니다.
- 양방향/연관 관계 JSON 순환이 생길 수 있는 필드는 `@JsonIgnore`를 사용합니다.
- Frontend에 필요한 최소 식별자는 getter로 별도 노출할 수 있습니다.

```java
@JsonIgnore
private Product product;

public Long getProductId() {
    return product != null ? product.getId() : null;
}
```

#### Repository 규칙

- 기본 CRUD는 `JpaRepository<Entity, Long>`를 상속합니다.
- 단순 조건 조회는 Spring Data JPA 메서드 이름 규칙을 우선 사용합니다.
- 연관 Entity를 함께 로딩해야 하면 `@Query`와 `JOIN FETCH`를 사용합니다.

```java
List<ProductModel> findByProduct_IdOrderByIdAsc(Long productId);
```

### 주석 규칙

- 복잡한 흐름, API 매핑, JPA 연관 관계처럼 유지보수자가 알아야 할 의도를 설명합니다.
- 코드가 그대로 설명하는 내용은 주석으로 반복하지 않습니다.
- 기존 코드처럼 한국어 주석을 사용할 수 있습니다.

### Git/문서 규칙

이 저장소를 push할 때는 README도 함께 갱신합니다.

1. `README.md` 상단 `최종 수정일`을 push 날짜로 변경합니다.
2. `## 최종 수정 내용` 섹션에 이번 변경 요약을 작성합니다.
3. 필요 시 `## 수정 이력`에 한 줄을 추가합니다.
4. `backend/data/`의 H2 DB 파일, `backend/.gradle/`, `backend/build/`, `node_modules/`는 커밋하지 않습니다.

---

## API 연동 가이드

### 기본 원칙

Frontend는 Backend 절대 주소를 직접 호출하지 않고 항상 `/api` 상대 경로를 사용합니다.

```ts
return request('/api/products', undefined, '상품 목록을 불러오지 못했습니다.');
```

개발 중 브라우저는 `http://localhost:5173/api/products`로 요청하지만, Vite가 다음 주소로 프록시합니다.

```text
http://localhost:5173/api/products
  -> http://localhost:8081/api/products
```

### 공통 request 래퍼

`frontend/src/api.ts`의 `request<T>()`가 모든 fetch 호출을 감쌉니다.

처리 책임:

1. 네트워크 오류를 Backend 미실행 안내로 변환
2. HTTP 4xx/5xx를 사용자 메시지로 변환
3. 서버 에러 응답의 `message`가 있으면 상세 메시지에 연결
4. `204 No Content`는 `undefined`로 처리
5. JSON 응답만 `response.json()`으로 파싱

API를 추가할 때는 이 래퍼를 재사용합니다.

```ts
const JSON_HEADERS = { 'Content-Type': 'application/json' };

export const exampleApi = {
  list(): Promise<Example[]> {
    return request('/api/examples', undefined, '예시 목록을 불러오지 못했습니다.');
  },
  create(payload: ExamplePayload): Promise<Example> {
    return request(
      '/api/examples',
      { method: 'POST', headers: JSON_HEADERS, body: JSON.stringify(payload) },
      '예시 등록에 실패했습니다.',
    );
  },
};
```

### 현재 API 목록

#### 상품 API

Backend Controller: `ProductController.java`
Frontend API 객체: `productsApi`

| Method | URL | 응답 | 설명 |
| --- | --- | --- | --- |
| GET | `/api/products` | `Product[]` | 상품 전체 조회 |
| GET | `/api/products/{id}` | `Product` | 상품 단건 조회 |
| POST | `/api/products` | `Product` | 상품 등록, 201 Created |
| PUT | `/api/products/{id}` | `Product` | 상품 수정 |
| DELETE | `/api/products/{id}` | 없음, 204 No Content | 상품 삭제, 연결 품목 먼저 삭제 |

`Product` 타입:

```ts
export interface Product {
  id?: number;
  name: string;
  menuCode?: string;
  category: string;
  price: number;
  stock: number;
}
```

주의:

- 현재 `ProductController.update()`는 `name`, `category`, `price`, `stock`을 갱신합니다.
- `menuCode`는 생성 payload 타입에 포함되어 있으나, 현재 update 메서드에서는 별도 setter 호출이 없습니다. 메뉴코드 수정 동작을 완성하려면 Backend update에도 `existing.setMenuCode(product.getMenuCode())`를 추가해야 합니다.

#### 품목 API

Backend Controller: `ProductModelController.java`
Frontend API 객체: `productModelsApi`

| Method | URL | 응답 | 설명 |
| --- | --- | --- | --- |
| GET | `/api/products/{productId}/models` | `ProductModel[]` | 특정 상품의 품목 목록 |
| GET | `/api/products/{productId}/models/{id}` | `ProductModel` | 품목 단건 조회 |
| POST | `/api/products/{productId}/models` | `ProductModel` | 품목 등록, 201 Created |
| PUT | `/api/products/{productId}/models/{id}` | `ProductModel` | 품목 수정 |
| DELETE | `/api/products/{productId}/models/{id}` | 없음, 204 No Content | 품목 삭제 |

`ProductModel` 타입:

```ts
export interface ProductModel {
  id?: number;
  productId?: number;
  modelName: string;
  modelCode: string;
  price: number;
  stock: number;
}
```

주의:

- 품목은 항상 특정 상품 하위에 속합니다.
- Backend는 `productId` 존재 여부를 먼저 확인합니다.
- `ProductModel.product`는 JSON 순환 참조를 막기 위해 `@JsonIgnore` 처리되어 있습니다.
- Frontend 표시용 `productId`는 `getProductId()` getter로 내려옵니다.

#### 자재 API

Backend Controller: `MaterialController.java`
Frontend API 객체: `materialsApi`

| Method | URL | 응답 | 설명 |
| --- | --- | --- | --- |
| GET | `/api/materials` | `Material[]` | 자재 전체 조회 |
| GET | `/api/materials/{id}` | `Material` | 자재 단건 조회 |
| POST | `/api/materials` | `Material` | 자재 등록, 201 Created |
| PUT | `/api/materials/{id}` | `Material` | 자재 수정 |

`Material` 타입:

```ts
export interface Material {
  id?: number;
  groupCode: string;
  groupName: string;
  materialCode: string;
  materialName: string;
  category: string;
  unit: string;
  supplier: string;
  status: string;
  location: string;
  stock: number;
  remark: string;
}
```

주의:

- 현재 자재 삭제 API는 없습니다.
- 자재 조회 화면의 필터링은 Backend query parameter가 아니라 Frontend 메모리 필터(`useMemo`)로 처리합니다.
- 자재그룹코드와 자재그룹명은 `frontend/src/config/materialGroups.ts`의 정적 설정과 Backend 초기 데이터 보정 로직을 함께 사용합니다.

### API 추가 절차

새 도메인 API를 추가할 때는 다음 순서로 진행합니다.

1. Backend Entity 추가
   - `@Entity`, `@Table`, `id`, 기본 생성자, getter/setter 작성
2. Backend Repository 추가
   - `JpaRepository<NewEntity, Long>` 상속
3. Backend Controller 추가
   - `/api/...` prefix 결정
   - list/get/create/update/delete 메서드 작성
4. Frontend API 타입 추가
   - `frontend/src/api.ts`에 `interface`, `Payload`, API 객체 작성
5. Custom Hook 추가
   - `frontend/src/hooks/useNewDomain.ts`
   - `loading`, `error`, `load`, `create`, `update` 등 관리
6. 화면 또는 컴포넌트 연결
   - `pages/`에 라우트 화면 추가
   - 필요 시 `App.tsx`, `menuConfig.ts`에 라우트/메뉴 추가
7. 실행 확인
   - Backend 실행
   - Frontend 실행
   - 브라우저 또는 curl로 CRUD 확인

### 에러 처리 기준

Backend:

```java
throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Product not found");
```

Frontend:

```ts
try {
  setProducts(await productsApi.list());
} catch (e) {
  setError(e instanceof Error ? e.message : '상품 목록을 불러오지 못했습니다.');
}
```

권장 메시지 형식:

- 목록 조회: `{도메인} 목록을 불러오지 못했습니다.`
- 단건 조회: `{도메인}을/를 불러오지 못했습니다.`
- 등록: `{도메인} 등록에 실패했습니다.`
- 수정: `{도메인} 수정에 실패했습니다.`
- 삭제: `{도메인} 삭제에 실패했습니다.`

---

## Form 처리 가이드

> 사용자가 요청한 "From 처리 가이드"는 화면 입력 폼을 의미하는 "Form 처리 가이드"로 정리합니다.

### Form 처리 기본 흐름

이 프로젝트의 Form은 다음 흐름을 따릅니다.

```text
초기값 정의
  -> useState로 Form 상태 생성
  -> input/select onChange로 필드 갱신
  -> 저장 버튼 클릭
  -> payload 정규화
  -> create/update API 호출
  -> 목록 reload
  -> Form 초기화 또는 view 모드 전환
```

### 상품 Form

관련 파일:

- `frontend/src/utils/productForm.ts`
- `frontend/src/pages/ProductManagementPage.tsx`
- `frontend/src/hooks/useProducts.ts`
- `frontend/src/api.ts`

초기값:

```ts
export const emptyProductForm: ProductPayload = {
  name: '',
  menuCode: '',
  category: '',
  price: 0,
  stock: 0,
};
```

API 데이터에서 Form 데이터로 변환:

```ts
export function toProductForm(product: Product): ProductPayload {
  return {
    name: product.name,
    menuCode: getProductMenuCode(product),
    category: product.category,
    price: product.price,
    stock: product.stock,
  };
}
```

저장 처리:

```ts
const handleProductSubmit = async () => {
  setProductsError(null);
  try {
    if (selectedProductId) {
      const updated = await updateProduct(selectedProductId, productForm);
      setProductForm(toProductForm(updated));
      setSelectedProductName(updated.name);
      setActiveMenuCode(getProductMenuCode(updated));
    } else {
      await createProduct(productForm);
      resetProductForm();
    }
  } catch (e) {
    setProductsError(e instanceof Error ? e.message : '상품 저장에 실패했습니다.');
  }
};
```

작성 규칙:

- `selectedProductId`가 있으면 수정, 없으면 등록으로 판단합니다.
- 수정 성공 후에는 서버 응답을 다시 `toProductForm()`에 통과시켜 Form 상태를 최신화합니다.
- 신규 등록 성공 후에는 선택 상태와 Form을 초기화합니다.
- 숫자 필드는 input 단계에서 `Number()`로 변환합니다.

### 품목 Form

관련 파일:

- `frontend/src/utils/modelForm.ts`
- `frontend/src/pages/ProductManagementPage.tsx`
- `frontend/src/hooks/useProductModels.ts`
- `frontend/src/api.ts`

초기값:

```ts
export const emptyModelForm: ProductModelPayload = {
  modelName: '',
  modelCode: '',
  price: 0,
  stock: 0,
};
```

API 데이터에서 Form 데이터로 변환:

```ts
export function toModelForm(model: ProductModel): ProductModelPayload {
  return {
    modelName: model.modelName,
    modelCode: model.modelCode,
    price: model.price,
    stock: model.stock,
  };
}
```

저장 처리:

```ts
const handleModelSubmit = async () => {
  if (!selectedProductId) return;
  setModelsError(null);
  try {
    if (editingModelId) {
      await updateModel(selectedProductId, editingModelId, modelForm);
    } else {
      await createModel(selectedProductId, modelForm);
    }
    resetModelForm();
  } catch (e) {
    setModelsError(e instanceof Error ? e.message : '모델 저장에 실패했습니다.');
  }
};
```

작성 규칙:

- 품목 Form은 반드시 선택된 상품(`selectedProductId`)이 있을 때만 저장합니다.
- `editingModelId`가 있으면 수정, 없으면 등록입니다.
- 저장 후에는 `useProductModels` 내부에서 해당 상품의 품목 목록을 다시 로드합니다.
- Form 초기화 시 `editingModelId`도 함께 `null`로 되돌립니다.

### 자재 Form

관련 파일:

- `frontend/src/pages/MaterialWindowPage.tsx`
- `frontend/src/config/materialGroups.ts`
- `frontend/src/hooks/useMaterials.ts`
- `frontend/src/api.ts`

자재 Form은 `DetailMode`로 상태를 구분합니다.

```ts
type DetailMode = 'view' | 'edit' | 'new';
```

| mode | 의미 | 입력 가능 여부 |
| --- | --- | --- |
| `view` | 목록에서 선택한 자재 상세 조회 | 불가 |
| `edit` | 선택한 자재 수정 | 가능 |
| `new` | 신규 자재 등록 | 가능 |

초기값:

```ts
const emptyDetail: Material = {
  groupCode: '',
  groupName: '',
  materialCode: '',
  materialName: '',
  category: '',
  unit: '',
  supplier: '',
  status: '',
  location: '',
  stock: 0,
  remark: '',
};
```

payload 변환:

```ts
function toPayload(material: Material): MaterialPayload {
  return {
    groupCode: material.groupCode.trim(),
    groupName: material.groupName.trim(),
    materialCode: material.materialCode.trim(),
    materialName: material.materialName.trim(),
    category: material.category,
    unit: material.unit,
    supplier: material.supplier.trim(),
    status: material.status,
    location: material.location.trim(),
    stock: Number(material.stock) || 0,
    remark: material.remark.trim(),
  };
}
```

저장 처리:

```ts
const handleSave = async () => {
  const payload = toPayload(detail);

  if (!payload.materialCode || !payload.materialName) {
    setDetailError('자재코드와 자재명은 필수입니다.');
    return;
  }

  setSaving(true);
  setDetailError(null);
  try {
    if (mode === 'new') {
      const created = await materialsApi.create(payload);
      await load();
      setSelectedId(created.id ?? null);
      setDetail(created);
      setMode('view');
    } else if (mode === 'edit' && selectedId) {
      const updated = await materialsApi.update(selectedId, payload);
      await load();
      setDetail(updated);
      setMode('view');
    }
  } catch (e) {
    setDetailError(e instanceof Error ? e.message : '저장에 실패했습니다.');
  } finally {
    setSaving(false);
  }
};
```

작성 규칙:

- 저장 전 `toPayload()`에서 문자열 trim과 숫자 변환을 수행합니다.
- 필수값 검증은 API 호출 전에 수행합니다.
- 저장 중에는 `saving` 상태로 저장 버튼을 비활성화합니다.
- 저장 성공 후에는 목록을 다시 로드하고 상세 모드를 `view`로 되돌립니다.
- 자재그룹코드와 자재그룹명은 서로 연동됩니다.

```ts
const handleDetailGroupCodeChange = (groupCode: string) => {
  const matched = findGroupByCode(groupCode);
  setDetail((prev) => ({
    ...prev,
    groupCode,
    groupName: matched?.groupName ?? '',
  }));
};
```

### Form 상태 설계 기준

#### 1. 초기값은 재사용 가능하게 분리

상품/품목처럼 여러 화면이나 핸들러에서 초기화가 반복되는 Form은 `utils/`로 분리합니다.

```ts
setProductForm(emptyProductForm);
setModelForm(emptyModelForm);
```

자재처럼 특정 화면 내부에서만 쓰는 상세 상태는 페이지 내부 상수로 둘 수 있습니다.

#### 2. API 응답과 Form 값을 분리

API 응답에는 `id`, `productId`처럼 화면 입력에 필요 없는 값이 포함될 수 있습니다. Form에는 사용자가 입력하거나 저장 payload로 보낼 값만 둡니다.

```ts
export type ProductModelPayload = Omit<ProductModel, 'id' | 'productId'>;
```

#### 3. 선택 상태와 편집 상태를 분리

상품/품목 화면:

- `selectedProductId`: 현재 선택된 상품
- `editingModelId`: 현재 수정 중인 품목
- `productForm`: 상품 입력값
- `modelForm`: 품목 입력값

자재 화면:

- `selectedId`: 현재 선택된 자재
- `mode`: view/edit/new
- `detail`: 상세 Form 입력값
- `saving`: 저장 진행 여부

#### 4. 목록 갱신은 Hook에 위임

상품/품목 Hook은 create/update/delete 후 목록을 다시 로드합니다.

```ts
const update = useCallback(async (id: number, payload: ProductPayload) => {
  setError(null);
  const updated = await productsApi.update(id, payload);
  await load();
  return updated;
}, [load]);
```

화면은 저장 성공 후 필요한 UI 상태만 정리합니다.

#### 5. 검색 Form과 상세 Form을 분리

자재 화면은 검색 조건과 상세 입력값을 분리합니다.

- 검색 조건 입력 상태: `filterGroupCode`, `filterMaterialCode`, `filterCategory`
- 실제 적용된 검색 조건: `searchCriteria`
- 상세 입력 상태: `detail`

이렇게 하면 사용자가 검색 필드를 입력하는 중에는 목록이 즉시 흔들리지 않고, `조회` 버튼을 눌렀을 때만 필터가 적용됩니다.

### 새 Form 추가 체크리스트

- [ ] API 응답 타입과 payload 타입을 `api.ts`에 정의했는가?
- [ ] 빈 Form 초기값을 정의했는가?
- [ ] API 응답을 Form 값으로 변환하는 함수가 필요한가?
- [ ] 숫자, 공백, 필수값을 저장 전에 정규화/검증하는가?
- [ ] 등록/수정 모드를 구분하는 상태가 명확한가?
- [ ] 저장 중 중복 클릭을 막아야 하는가?
- [ ] 저장 성공 후 목록 reload와 Form 초기화가 되는가?
- [ ] 에러 메시지가 화면에 표시되는가?
- [ ] 선택 ID가 없을 때 수정/삭제 요청을 막는가?

### 권장 Form 파일 배치

도메인이 커질수록 다음 구조를 권장합니다.

```text
frontend/src/utils/
  productForm.ts
  modelForm.ts
  materialForm.ts      # 자재 Form 로직이 커지면 분리

frontend/src/hooks/
  useProducts.ts
  useProductModels.ts
  useMaterials.ts
```

자재 화면의 `emptyDetail`, `toPayload`, `DetailMode`가 다른 컴포넌트에서도 필요해지면 `frontend/src/utils/materialForm.ts`로 이동합니다.
