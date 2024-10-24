# 🔑 **로그인 시도 처리 및 트랜잭션 문제 해결**

---

### 1️⃣ **로그인 시도 코드**  
(비밀번호 일치 확인 | 틀렸을 경우 로그인 시도 횟수 증가 | 3회 이상 틀렸을 경우 계정 잠금)


```java
/**
     * 로그인
     * @param request
     * @return
     */
    @Transactional
    public String signInAuth(AuthSignInRequestDto request, HttpServletResponse response) {

        // 직원 로그인
        if (request.getRole().equals(UserRole.MASTER.name()) || request.getRole().equals(UserRole.MANAGER.name())) {

            // 가입 여부 확인
            Employee findEmployee = employeeRepository.findByUsername(request.getUsername()).orElseThrow(() ->
                    new GlobalCustomException(ErrorCode.USER_NOT_FOUND));

            // 비밀번호 일치 확인
            if (!passwordEncoder.matches(request.getPassword(), findEmployee.getPassword())) {
                throw new GlobalCustomException(ErrorCode.EMPLOYEE_PASSWORD_BAD_REQUEST);
            }


            String token = jwtUtil.createToken(findEmployee.getId().toString(), findEmployee.getUsername(), findEmployee.getRole().name());

            // 응답 헤더에 토큰 추가
            response.addHeader(JwtUtil.AUTHORIZATION_HEADER, token);

            return "login successful";

        } else { // 회원 로그인

            // 가입 여부 확인
            Customer findCustomer = customerRepository.findByUsername(request.getUsername()).orElseThrow(() ->
                    new GlobalCustomException(ErrorCode.USER_NOT_FOUND));

            // 비밀번호 6회 이상 오류로 계정 잠김 에러
            if (findCustomer.isAccountLock()) {
                throw new GlobalCustomException(ErrorCode.ACCOUNT_LOCKED);
            }

            // 비밀번호 일치 확인 | 틀렸을 경우 로그인 시도 횟수 증가 | 3회 이상 틀렸을 경우 계정 잠금
            if (!passwordEncoder.matches(request.getPassword(), findCustomer.getPassword())) {
                // 로그인 시도 횟수 +1 증가 | 계정 잠금 활성화
                userService.updateLoginAttempts(request.getUsername());


                throw new GlobalCustomException(ErrorCode.CUSTOMER_PASSWORD_BAD_REQUEST);

            }

            // 로그인 성공 시 시도 횟수 초기화
            findCustomer.resetLoginAttemps();

            String token = jwtUtil.createToken(findCustomer.getId().toString(), findCustomer.getUsername(), findCustomer.getRole().name());

            // 응답 헤더에 토큰 추가
            response.addHeader(JwtUtil.AUTHORIZATION_HEADER, token);

            return "login successful";
        }
    }
```

### 2️⃣ **로그인 시도 횟수 증가 및 계정 잠금 활성화**

```java
/**
     * 로그인 시도 횟수 +1 증가
     * 계정 잠금 활성화
     * @param username
     */
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void updateLoginAttempts(String username) {

        Customer findCustomer = customerRepository.findByUsername(username).orElseThrow(() -> new GlobalCustomException(ErrorCode.USER_NOT_FOUND));

        findCustomer.loginAttempsCount();
        if (findCustomer.getLoginAttempts() >= 3) {
            findCustomer.accountLock();
        }
    }
```

---

### 🚨 **문제 상황**

- [ ] **1번 코드**(로그인 처리)와 **2번 코드**(로그인 시도 횟수 증가 및 계정 잠금 처리)가 **같은 서비스 내**에 있을 때 문제가 발생했습니다.  
  - **1번 코드에서 예외가 발생**하면, 트랜잭션 전체가 롤백되어 **2번 코드의 로그인 시도 횟수 증가 작업도 롤백**되었습니다.  
  - 이로 인해 **로그인 시도 횟수가 제대로 처리되지 않는 문제**가 발생했습니다.

- [ ] 그러나 **1번과 2번 코드를 다른 서비스에 분리**하니, **1번에서 에러가 발생해도 2번 코드의 작업은 롤백되지 않고 정상적으로 실행**되었습니다.  
  - **트랜잭션 관리**가 개선되어, 비밀번호 오류 시에도 **정상적으로 시도 횟수가 증가**했습니다.

---

### 🔍 **문제 원인**

- [ ] **트랜잭션 범위 문제**  
  - 두 메서드가 같은 서비스 내에 있으면 기본적으로 **하나의 트랜잭션**으로 처리됩니다.  
  - 이 경우 **1번 코드에서 예외가 발생**하면 트랜잭션 전체가 롤백되며, **2번 코드의 작업도 함께 롤백**됩니다.

- [ ] **Propagation.REQUIRES_NEW 설정 미적용**  
  - 2번 코드에 **Propagation.REQUIRES_NEW**를 적용해 새로운 트랜잭션을 시작하도록 했으나,  
    **같은 서비스 내에서는 트랜잭션 관리자가 이를 제대로 처리하지 못했습니다.**  
  - 이는 **모든 작업이 동일한 트랜잭션 경계 내에서 처리**되도록 설계된 것이 원인입니다.

---

### 🛠️ **해결 과정**

- [ ] **1번 코드와 2번 코드를 각각 다른 서비스에 분리**하여, 두 코드가 **독립적인 트랜잭션**으로 동작하도록 수정했습니다.  
- 이로 인해 **1번 코드에서 발생한 예외가 2번 코드에 영향을 주지 않게 되었고**, 비밀번호 오류 시에도 **로그인 시도 횟수가 정상적으로 증가**하도록 처리했습니다.

---

### 🔧 **해결 전략**

- [ ] **트랜잭션 분리**  
  - **트랜잭션 전파 속성**을 활용해, **중요한 작업이나 독립적인 로직은 별도의 서비스로 분리**했습니다.  
  - **Propagation.REQUIRES_NEW**를 사용해 **새로운 트랜잭션**을 시작하도록 처리했습니다.

- [ ] **서비스 분리**  
  - 1번 코드와 2번 코드를 **각각 다른 서비스**에 위치시켜, **트랜잭션이 독립적으로 관리**되도록 설계했습니다.  
  - 이를 통해 **각각의 에러가 다른 작업에 영향을 미치지 않도록 처리**했습니다.

---

### 🏁 **결과 및 교훈**

- [ ] **트랜잭션 관리**  
  - 트랜잭션 경계 내에서 처리해야 할 작업을 **명확히 분리**하는 것이 중요합니다.  
  - 특히, **독립적인 작업은 서로 다른 트랜잭션**에서 수행되도록 설계하는 것이 유지보수와 확장성에 유리합니다.

- [ ] **트랜잭션 전파 속성의 이해**  
  - **Propagation.REQUIRES_NEW**는 새로운 트랜잭션을 시작하지만, **같은 서비스 내에서는 올바르게 동작하지 않을 수 있습니다.**  
  - 이러한 상황에서는 **서비스를 분리**하여 **트랜잭션 관리자가 독립적으로 트랜잭션을 제어**할 수 있도록 해야 합니다.

- [ ] **에러 처리 전략**  
  - 모든 에러 발생 시 **전체 작업을 롤백하는 것이 항상 좋은 것은 아닙니다.**  
  - **부분적인 작업은 롤백되지 않도록 설계**할 필요가 있으며, 이를 위해 적절한 **트랜잭션 전파 설정과 분리된 로직 관리**가 중요합니다.

