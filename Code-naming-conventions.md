## Class naming

| Layer                  | Postfix                | Example                              |
| ---------------------  | ---------------------- | ------------------------------------ |
| data - remote          | `*Request` `*Response` | `GetTokenRequest` `GetTokenResponse` |
| data - database        | `*Entity`              | `TokenEntity`                        |
| data - domain          | -                      | `Token`                              |
| any - mapper           | `*Mapper`               | `TokenMapper`                        |
| presentation - adapter | `*Item`                | `TokenItem`                          |


 