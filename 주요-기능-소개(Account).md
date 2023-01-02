### 📌 Account
</br>

## ✔️ 계좌 생성 


## 💻 code
<details>
<summary>AccountController.java</summary>
<pre><code>
@RestController
@RequiredArgsConstructor
public class AccountController {
    private final AccountService accountService;

   @PostMapping("/account")
   public CreateAccount.Response createAccount(
       @RequestBody @Valid CreateAccount.Request request
   ) {
        return from(accountService.createAccount(request.getUserId(),
               request.getInitialBalance())
        );
    }

</pre></code>

</details>
<details>
<summary>AccountService.java</summary>
<pre><code>
@Service
@RequiredArgsConstructor
public class AccountService {
    private final AccountRepository accountRepository;
    private final AccountUserRepository accountUserRepository;

    /**
     * 사용자가 있는지 조회
     * 계좌의 번호를 생성하고
     * 계좌를 저장하고, 그 정보를 넘긴다.
     */
    @Transactional
    public AccountDto createAccount(Long userId, Long initialBalance) {
        AccountUser accountUser = getAccountUser(userId);

        validateCreateAccount(accountUser);

        String newAccountNumber = createAccountNums();

        return fromEntity(
                accountRepository.save(Account.builder()
                        .accountUser(accountUser)
                        .accountStatus(IN_USE)
                        .accountNumber(newAccountNumber)
                        .balance(initialBalance)
                        .registeredAt(LocalDateTime.now())
                        .build())
        );
private String createAccountNums() {
        Random random = new Random();
        String accountNums = "";
        do {
            for (int i = 0; i < 10; i++) {
                accountNums += String.valueOf(random.nextInt(9));
            }
        } while (accountRepository.existsAccountByAccountNumber(accountNums));

        return accountNums;
    }
}
</code></pre>
</details>
<details>
<summary>CreateAccount.java</summary>

    public class CreateAccount {
        @Getter
        @Setter
        @AllArgsConstructor
        public static class Request {
            @NotNull
            @Min(1)
            private Long userId;

            @NotNull
            @Min(0)
            private Long initialBalance;
        }

        @Getter
        @Setter
        @NoArgsConstructor
        @AllArgsConstructor
        @Builder
        public static class Response {
            private Long userId;
            private String accountNumber;
            private LocalDateTime registeredAt;

            public static Response from(AccountDto accountDto) {
                return Response.builder()
                        .userId(accountDto.getUserId())
                        .accountNumber(accountDto.getAccountNumber())
                        .registeredAt(accountDto.getRegisteredAt())
                        .build();
        }
    }
}

</details>
<details>
<summary>AccountDto.java</summary>
<pre><code>
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class AccountDto {
    private Long userId;
    private String accountNumber;
    private Long balance;

    private LocalDateTime registeredAt;
    private LocalDateTime unRegisteredAt;

    public static AccountDto fromEntity(Account account) {
        return AccountDto.builder()
                .userId(account.getAccountUser().getId())
                .accountNumber(account.getAccountNumber())
                .balance(account.getBalance())
                .registeredAt(account.getRegisteredAt())
                .unRegisteredAt(account.getUnRegisteredAt())
                .build();
    }
}
</pre></code>
</details>


---

## ✔️ 계좌 삭제

## 💻 code
<details>
<summary>AccountController.java</summary>

    @DeleteMapping("/account")
        public DeleteAccount.Response deleteAccount(
                @RequestBody @Valid DeleteAccount.Request request
        ) {
            return DeleteAccount.Response.from(
                    accountService.deleteAccount(
                            request.getUserId(),
                            request.getAccountNumber()
                    )
            );
        }

</details>
<details>
<summary>AccountService.java</summary>
<pre><code>

    @Transactional
    public AccountDto deleteAccount(Long userId, String accountNumber) {
        AccountUser accountUser = getAccountUser(userId);

        Account account = accountRepository.findByAccountNumber(accountNumber)
                .orElseThrow(() -> new AccountException(ACCOUNT_NOT_FOUND));

        validateDeleteAccount(accountUser, account);

        account.setAccountStatus(UNREGISTERED);
        account.setUnRegisteredAt(LocalDateTime.now());

        accountRepository.save(account);

        return AccountDto.fromEntity(account);
    }

</pre></code>
</details>

<details>
<summary>DeleteAccount.java</summary>
<pre><code>

   public class DeleteAccount {
    @Getter
    @Setter
    @AllArgsConstructor
    public static class Request {
        @NotNull
        @Min(1)
        private Long userId;

        @NotBlank
        @Size(min = 10, max = 10)
        private String accountNumber;
    }

    @Getter
    @Setter
    @NoArgsConstructor
    @AllArgsConstructor
    @Builder
    public static class Response {
        private Long userId;
        private String accountNumber;
        private LocalDateTime unRegisteredAt;

        public static Response from(AccountDto accountDto) {
            return Response.builder()
                    .userId(accountDto.getUserId())
                    .accountNumber(accountDto.getAccountNumber())
                    .unRegisteredAt(accountDto.getUnRegisteredAt())
                    .build();
        }
    }
}

</pre></code>
</details>
<details>
<summary>AccountDto.java</summary>
<pre><code>
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class AccountDto {
    private Long userId;
    private String accountNumber;
    private Long balance;

    private LocalDateTime registeredAt;
    private LocalDateTime unRegisteredAt;

    public static AccountDto fromEntity(Account account) {
        return AccountDto.builder()
                .userId(account.getAccountUser().getId())
                .accountNumber(account.getAccountNumber())
                .balance(account.getBalance())
                .registeredAt(account.getRegisteredAt())
                .unRegisteredAt(account.getUnRegisteredAt())
                .build();
    }
}
</pre></code>
</details>


---

## ✔️ 계좌 조회

## 💻 code
<details>
<summary>AccountController.java</summary>
<pre><code>
 @GetMapping("/account/{userId}")
    public List<AccountInfo> getAccountsByUserId(
            @PathVariable Long userId
    ) {
        return accountService.getAccountByUserId(userId)
                .stream().map(accountDto ->
                        AccountInfo.builder()
                        .accountNumber(accountDto.getAccountNumber())
                        .balance(accountDto.getBalance())
                        .build())
                .collect(Collectors.toList());
    }
</pre></code>


</details>
<details>
<summary>AccountService.java</summary>
<pre><code>
@Transactional
    public List<AccountDto> getAccountByUserId(Long userId) {
        AccountUser accountUser = getAccountUser(userId);

        List<Account> accounts = accountRepository
                .findByAccountUser(accountUser);

        return accounts.stream()
                .map(account -> AccountDto.fromEntity(account))
                .collect(Collectors.toList());
    }
</pre></code>
</details>
<details>
<summary>AccountInfo.java</summary>
<pre><code>
@Getter
@Setter
@AllArgsConstructor
@NoArgsConstructor
@Builder
public class AccountInfo {
    private String accountNumber;
    private Long balance;
}
</pre></code>
</details>
<details>
<summary>AccountDto.java</summary>
<pre><code>
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class AccountDto {
    private Long userId;
    private String accountNumber;
    private Long balance;

    private LocalDateTime registeredAt;
    private LocalDateTime unRegisteredAt;

    public static AccountDto fromEntity(Account account) {
        return AccountDto.builder()
                .userId(account.getAccountUser().getId())
                .accountNumber(account.getAccountNumber())
                .balance(account.getBalance())
                .registeredAt(account.getRegisteredAt())
                .unRegisteredAt(account.getUnRegisteredAt())
                .build();
    }
}
</pre></code>
</details>



