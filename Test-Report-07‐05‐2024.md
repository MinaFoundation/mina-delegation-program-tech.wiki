# Full E2E Test

### Status: :heavy_check_mark:  

| date | Mina daemon | uptime-service-backend | uptime-service-validation | stateless-verification-tool / submission-updater | E2E Test Result | Notes | 
|-|-|-|-|-|-|-|
|2024-05-22| [2.0.0berkeley_rc1](https://github.com/MinaProtocol/mina/releases/tag/2.0.0berkeley_rc1) | [2.0.0rc8](https://github.com/MinaFoundation/uptime-service-backend/releases/tag/2.0.0rc8) |[2.0.0rc6](https://github.com/MinaFoundation/uptime-service-validation/releases/tag/2.0.0rc6)|[2.0.0rc3](https://github.com/MinaFoundation/submission-updater/releases/tag/2.0.0rc3) | [PASSED](https://github.com/MinaFoundation/mina-delegation-program-tech/actions/runs/9192271024) | validations run with full check and PostgreSQL as submission storage; uptime-service-validation 2.0.0rc6 - the changes only in db creation/initialization script |
|2024-05-08| [2.0.0berkeley_rc1](https://github.com/MinaProtocol/mina/releases/tag/2.0.0berkeley_rc1) | [2.0.0rc8](https://github.com/MinaFoundation/uptime-service-backend/releases/tag/2.0.0rc8) |[2.0.0rc5](https://github.com/MinaFoundation/uptime-service-validation/releases/tag/2.0.0rc5)|[2.0.0rc3](https://github.com/MinaFoundation/submission-updater/releases/tag/2.0.0rc3) | [PASSED](https://github.com/MinaFoundation/mina-delegation-program-tech/actions/runs/9004895904) | validations run with full check and PostgreSQL as submission storage |
|2024-05-07| [2.0.0berkeley_rc1](https://github.com/MinaProtocol/mina/releases/tag/2.0.0berkeley_rc1) | [2.0.0rc8](https://github.com/MinaFoundation/uptime-service-backend/releases/tag/2.0.0rc8) |[2.0.0rc4](https://github.com/MinaFoundation/uptime-service-validation/releases/tag/2.0.0rc4)|[2.0.0rc3](https://github.com/MinaFoundation/submission-updater/releases/tag/2.0.0rc3) | [PASSED](https://github.com/MinaFoundation/mina-delegation-program-tech/actions/runs/8983275731) | validations run with full check and PostgreSQL as submission storage |

# Long E2E Test

### Status: :heavy_check_mark: 

# Load Test

### Status: :heavy_check_mark: 

| date | Submissions | uptime-service-backend | uptime-service-validation | stateless-verification-tool / submission-updater | Delegation Leaderboard | Notes | 
|-|-|-|-|-|-|-|
|2024-05-09| [rc1_qanet](https://github.com/MinaFoundation/mina-delegation-program-tech/tree/main/load_test/payload/rc1_qanet) | [2.0.0rc8](https://github.com/MinaFoundation/uptime-service-backend/releases/tag/2.0.0rc8) |[2.0.0rc5](https://github.com/MinaFoundation/uptime-service-validation/releases/tag/2.0.0rc5)|[2.0.0rc3](https://github.com/MinaFoundation/submission-updater/releases/tag/2.0.0rc3) | [2.0.0rc2](https://github.com/MinaFoundation/delegation-program-leaderboard/releases/tag/2.0.0rc2) | validations run with full check and PostgreSQL as submission storage |

### Test parameters:
 - users: 150, behaviour: submit request between 1-5 seconds
 - duration: 1h

### Submissions:
 - submissions total: 12255
 - submissions validated: 12255

### Report: 
https://minafoundation.github.io/mina-delegation-program-tech/load_test/results/2024-05-07/report_1.html
