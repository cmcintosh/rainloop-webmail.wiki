Known Hooks:

- **filter.application-config**  

`function filterApplicationConfig( \RainLoop\Config\Application() $oConfig ) {}`

- **main.fabrica**, **main.fabrica[2]**

`function mainFabrica(string $sName, array &$mResult) {}`
`function mainFabrica2(string $sName, array &$mResult, \RainLoop\Model\Account $oAccount) {}`

- **filter.fabrica**

`function filterFabrica(string $sName, array &$mResult, \RainLoop\Model\Account $oAccount) {}`

- **filter.acount (Actually for accounts)**

` function filterAcount(\RainLoop\Model\Account $oAccount) {} `

- **filter.login-credentials.step-1**

` function filterLoginCredentialsStep1(string &$sEmail, string &$sPassword) { } `


