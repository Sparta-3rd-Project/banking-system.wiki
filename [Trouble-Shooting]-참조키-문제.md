# ⚠️ **상품 디테일 저장 시 발생하는 예외 처리 문제**

---

### 🚨 **문제 상황**

- 상품 디테일을 저장한 후, **같은 내용을 다시 저장**하려고 할 때 예외가 발생합니다.
- 이 예외는 **Exception으로도 처리되지 않는 문제**로, 아래와 같은 에러가 발생합니다.

```java
{
    "timestamp": "2024-10-04T12:06:06.3467883",
    "status": 500,
    "error": "Internal Server Error",
    "message": "could not execute statement [ERROR: duplicate key value violates unique constraint \"p_checking_detail_pdf_info_id_key\"\n  Detail: Key (pdf_info_id)=(52) already exists.] [insert into p_checking_detail (checking_detail,created_at,created_by,deleted_at,deleted_by,fees,interest_rate,is_delete,pdf_info_id,terms_and_conditions,updated_at,updated_by,checking_detail_id) values (?,?,?,?,?,?,?,?,?,?,?,?,?)]; SQL [insert into p_checking_detail (checking_detail,created_at,created_by,deleted_at,deleted_by,fees,interest_rate,is_delete,pdf_info_id,terms_and_conditions,updated_at,updated_by,checking_detail_id) values (?,?,?,?,?,?,?,?,?,?,?,?,?)]; constraint [p_checking_detail_pdf_info_id_key]",
    "path": "/product/create/checking"
}
```

### 🔍 **문제 원인**

- 이 문제는 **`@Transactional` 어노테이션**을 사용하면서 발생한 문제입니다.
- **트랜잭션 경계** 내에서 **유니크 키(외래키) 관련 에러**가 발생했습니다.  
  이는 **"unique constraint violation"** 또는 **"constraint violation"** 에러로, 동일한 외래키 값이 **중복 저장**될 때 발생합니다.

#### **왜 발생했을까요?**

1️⃣ **트랜잭션 경계 내 처리 지연**  
   - **`@Transactional` 어노테이션**을 사용하면 **트랜잭션이 끝날 때까지** 데이터가 커밋되지 않습니다.  
   - 이로 인해, **동일한 외래키로 중복된 데이터**를 삽입하려고 할 때 충돌이 발생합니다.

2️⃣ **동시 요청 처리**  
   - 여러 클라이언트나 서비스에서 **동시에 동일한 데이터를 저장**하려 할 경우, 트랜잭션 내에서 충돌이 발생합니다.  
   - 트랜잭션 중에 데이터가 커밋되지 않기 때문에, **중복된 외래키 감지**가 늦어질 수 있습니다.

3️⃣ **트랜잭션 롤백 문제**  
   - 만약 중복된 외래키로 인해 예외가 발생하면, **트랜잭션이 롤백**됩니다.  
   - 이 과정에서 동일한 외래키를 다시 저장하려 하면, **rollback 처리 전 상태와 충돌**이 발생할 수 있습니다.

---

### ⚠️ **트랜잭션에서 발생하는 문제의 유형**

1️⃣ **이미 존재하는 외래키 중복 저장**  
   - 동일한 외래키를 사용해 데이터를 여러 번 저장하려 하면, 데이터베이스의 **유니크 제약 조건**에 의해 에러가 발생합니다.

2️⃣ **트랜잭션 경계 내 충돌**  
   - 트랜잭션이 **종료되기 전**에 다른 요청이 동일한 데이터를 사용하려 할 때 충돌이 발생합니다.

---

### 🛠️ **해결 방법**

1️⃣ **사전 확인 로직 추가**  
   - 트랜잭션 실행 전에 **외래키 값이 이미 존재하는지 확인하는 로직**을 추가합니다.  
   - 키가 이미 존재할 경우 **저장을 막고** 에러를 피할 수 있습니다.

2️⃣ **데이터베이스 제약 조건 변경**  
   - 상황에 따라 **유니크 제약 조건**을 완화하거나, 데이터 모델을 수정할 수 있습니다.

3️⃣ **Retry 로직 추가**  
   - 특정한 경우에는 **재시도 로직**을 통해 데이터베이스 충돌을 피할 수 있습니다.

4️⃣ **동시성 제어 적용**  
   - **Pessimistic Locking** 또는 **Optimistic Locking**을 사용해 **동시 요청**이 안전하게 처리되도록 합니다.

---

### 🏁 **결론**

이 문제는 **데이터베이스 동시성 제약** 또는 **트랜잭션 충돌(Transaction Conflict)**과 관련이 있습니다.  
적절한 **사전 확인 로직, 제약 조건 변경, 재시도 로직, 동시성 제어**를 통해 이러한 문제를 예방할 수 있습니다.
