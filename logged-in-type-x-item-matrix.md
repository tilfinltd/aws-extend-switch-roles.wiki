Welcome to the aws-extend-switch-roles wiki!

item                            | iam            | iam-switched   | federated        | federated-switched
------------------------------- | -------------- | -------------- | ---------------- | -------------------
awsc-login-display-name-account | 0000-1111-2222 | 0000-1111-2222 | 0000-1111-2222   | 0000-1111-2222 
awsc-role-display-name-account  |                | 3333-4444-5555 |                  | 3333-4444-5555 
awsc-login-display-name-user    | user           | user           | role/user@tilfin | role 
awsc-role-display-name-user     |                | role           |                  | role 
user-type-iam                   | X              |                |                  |  
user-type-federated             |                | X              | X                | X 
