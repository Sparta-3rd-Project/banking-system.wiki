## ❓ Spring Batch란 무엇인가?

> 💡 **Spring Batch**는 **대용량 데이터 처리 작업을 위한 프레임워크**로, **데이터의 일괄 처리(batch processing)**에 중점을 둔 스프링 프로젝트입니다.

---

👉 **Spring Batch**는 복잡한 대량 처리를 효율적으로 수행할 수 있도록 도와주며, **트랜잭션 관리, 로깅/추적, 재시도, 스킵, 병렬 처리** 등의 기능을 제공합니다.  
주로 **금융, 전자상거래, 보험, 제조업** 등 대규모 데이터 처리 환경에서 사용되기 때문에 이번 프로젝트에 적용해보기 좋은 기술이라고 판단하였습니다.

---

📍 **주요 개념**

- **Job**: Batch 작업의 최상위 수준으로, 여러 **Step**을 포함하며, **JobLauncher**를 통해 실행됩니다.
- **Step**: Job의 구성 요소로, 각 Step은 독립적인 실행 단위입니다. 데이터를 **읽고, 처리하고, 저장**하는 단계를 포함할 수 있습니다.
- **ItemReader**: 데이터를 **읽는 역할**을 합니다. 파일, 데이터베이스, 메시지 큐 등 다양한 소스로부터 데이터를 읽어들일 수 있습니다.
- **ItemProcessor**: **데이터를 가공**하는 역할을 합니다. 데이터 검증, 변환, 필터링 등의 작업을 수행할 수 있습니다.
- **ItemWriter**: **처리된 데이터를 저장**하는 역할을 합니다. 데이터베이스, 파일, 메시지 큐 등에 결과를 저장할 수 있습니다.
- **Chunk Processing**: **데이터를 청크 단위로 처리**하는 방식입니다. 일정량의 데이터를 읽고 처리한 후 **한 번에 저장**하는 방식으로 효율성을 극대화합니다.

---

➡️ **저희 조에서 Spring Batch로 작업할 내역은 다음과 같습니다:**

- **정기적으로 고객의 계좌 잔고와 거래 기록을 검증하는 작업**
- **자동 이체 일괄 처리**

---

## 🥊 Spring Batch  VS  Kafka

> 💡 **Kafka** 역시 **실시간으로 데이터를 처리하고 이벤트를 관리**할 수 있습니다. 대용량 데이터 처리가 가능하기 때문에 **Batch와 Kafka 중 어떤 기술을 적용할지 고민**이 됐습니다.

---

### ❓ **왜 Spring Batch를 선택했는가?**

🗼 최종적으로 **Spring Batch**를 채택한 이유는 다음과 같습니다:

1️⃣ **배치 처리의 적합성**  
   - Spring Batch는 **정기적이고 일괄적인 작업(batch jobs)을 처리**하는 데 특화되어 있습니다.  
   - 특정 시간에 대규모 데이터를 한 번에 처리하거나 **반복적으로 데이터를 처리**해야 하는 경우에 더 적합합니다.

2️⃣ **복잡한 트랜잭션 관리**  
   - Spring Batch는 **강력한 트랜잭션 관리** 기능을 제공합니다.  
   - 대규모 데이터 처리 중 실패한 작업을 **롤백**하거나, 오류가 발생한 데이터를 처리하는 과정에서 **재시도 메커니즘, 스킵(skip), 체크포인트(checkpoint)** 등의 기능을 쉽게 설정할 수 있습니다.  
   - Kafka는 **실시간 메시징**에 최적화되어 있으며, 트랜잭션 관리가 필요 없는 경우에 더 적합합니다.

3️⃣ **데이터 변환 및 검증 용이**  
   - Spring Batch는 **ItemReader, ItemProcessor, ItemWriter**를 통해 **데이터 읽기, 처리, 저장**의 단계를 쉽게 구성할 수 있습니다.  
   - 복잡한 데이터 변환 및 검증 작업이 필요한 경우 **세밀한 설정**이 가능해 유리합니다.

4️⃣ **스케줄링 작업 지원**  
   - Spring Batch는 **스케줄링 기능**을 내장하고 있어, 정해진 시간에 배치 작업을 자동으로 실행할 수 있습니다.  
   - 매일, 매주, 매월 등 **특정 시간에 대규모 데이터를 자동으로 처리**해야 하는 경우 유용합니다.

5️⃣ **데이터 처리량과 실시간 요구 사항**  
   - Spring Batch는 **실시간 처리가 필요 없는 작업**에 적합합니다.  
   - 일정 시간 동안 축적된 데이터를 **한꺼번에 처리**하는 경우에 효과적입니다.  
   - Kafka는 **실시간 데이터 스트리밍**에 최적화되어 있어, **이벤트 발생 즉시** 처리가 필요한 경우에 더 적합합니다. 그러나, 실시간 처리가 필요하지 않다면 **Spring Batch**가 더 나은 선택입니다.

---

## **결론**

Spring Batch는 **정기적이고 일괄적인 대규모 데이터 처리**에 적합하며, **복잡한 트랜잭션 관리와 스케줄링 작업**이 필요한 환경에서 유리합니다.  
Kafka는 **실시간 데이터 스트리밍**에 강점을 가지지만, 이번 프로젝트에서는 **실시간 처리 요구가 없기 때문에** Spring Batch를 선택했습니다.

---

## 🔽 **실제 적용**

```java
@Slf4j
@Configuration
public class FirstBatchJob {

    private final JobRepository jobRepository;
    private final PlatformTransactionManager platformManager;
    private final TransactionsRepository transactionsRepository;
    private final AccountRepository accountRepository;
    private final FirstBatchWriterRepository firstBatchWriterRepository;


    public FirstBatchJob(
            JobRepository jobRepository,
            @Qualifier("batchTransactionManager") PlatformTransactionManager platformManager,
            TransactionsRepository transactionsRepository,
            AccountRepository accountRepository,
            FirstBatchWriterRepository firstBatchWriterRepository) {
        this.jobRepository = jobRepository;
        this.platformManager = platformManager;
        this.transactionsRepository = transactionsRepository;
        this.accountRepository = accountRepository;
        this.firstBatchWriterRepository = firstBatchWriterRepository;
    }

    /** 모든 계좌 잔액과 각 계좌의 전체 거래 내역 비교
     *  1. 모든 계좌 아이디와 계좌 잔액을 읽어온다.
     *  2. 모든 계좌 거래 내역을 계좌 아이디별로 입금액, 출금액을 읽어온다.
     *  3. 모든 계좌에 대해 특정 계좌 잔액과 그 계좌의 거래 내역 합산을 비교한다.
     */
    @Bean
    public Job balanceVerificationJob(Step step1) {
        return new JobBuilder("balanceVerificationJob", jobRepository)
                .start(step1)
                .build();
    }

    @Bean
    public Step step1() {
        return new StepBuilder("step1", jobRepository)
                .<Account, FirstBatchWriter> chunk(10, platformManager)
                .reader(accountReader())
                .processor(accountProcessor())
                .writer(accountWriter())
                .build();
    }

    /** JPA 기반으로 Item을 읽을 때 사용
     *  1. 모든 계좌 아이디와 계좌 잔액을 읽어온다.
     */
    @Bean
    public RepositoryItemReader<Account> accountReader() {
        return new RepositoryItemReaderBuilder<Account>()
                .name("accountReader")
                .repository(accountRepository)  // 거래 데이터를 읽어옴
                .methodName("findAllAccountIdAndBalance")  // JPA 메서드를 통해 데이터를 읽음
                .pageSize(10)  // 페이징 크기 설정
                .sorts(Collections.singletonMap("accountId", Sort.Direction.ASC))  // 정렬 기준 설정
                .build();
    }
    
   
    // 거래 데이터를 처리하는 로직
    @Bean
    public ItemProcessor<Account, FirstBatchWriter> accountProcessor() {
        return account -> {

            // 현재 계좌 잔액
            BigDecimal currentBalance = account.getBalance();

            // 해당 계좌 아이디의 모든 거래 내역 불러오기
            List<FirstBatchTransactionsDto> transactions = transactionsRepository.findByAccountId(account.getAccountId());

            // 모든 입금액
            BigDecimal totalDeposit = transactions.stream()
                    .map(FirstBatchTransactionsDto::getDepositAmount)
                    .reduce(BigDecimal.ZERO, BigDecimal::add);

            // 모든 출금액
            BigDecimal totalWithdrawal = transactions.stream()
                    .map(FirstBatchTransactionsDto::getWithdrawalAmount)
                    .reduce(BigDecimal.ZERO, BigDecimal::add);

            // 입금액에서 출금액 제외
            BigDecimal calculatedBalance = totalDeposit.subtract(totalWithdrawal);

            // 계좌 잔액과 calculatedBalance 비교
            boolean isBalanceMatching = calculatedBalance.compareTo(currentBalance) == 0;

            // FirstBatchWriter 엔티티로 반환 (id는 자동 생성되므로 제외)
            return new FirstBatchWriter(null, account.getAccountId(), currentBalance, calculatedBalance, isBalanceMatching);
        };
    }


    @Bean
    public RepositoryItemWriter<FirstBatchWriter> accountWriter() {
        return new RepositoryItemWriterBuilder<FirstBatchWriter>()
                .repository(firstBatchWriterRepository)  // 처리된 결과를 저장할 때 새로운 엔티티 사용
                .methodName("save")
                .build();
    }
}
```