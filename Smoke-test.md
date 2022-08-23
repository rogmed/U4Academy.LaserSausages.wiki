The smoke tests consists in checking that the deployment of the project to the app service was done correctly, thus checking the HTTP connection.

# Smoke test code

The smoke test consist in a simple PowerShell script that executes an HTTP request to the healthcheck URI and check that the status code is OK. If it's OK, return 0 (correct exit code), if not, return $LASTEXITCODE (error exit code).

```powershell
$result = (Invoke-WebRequest -Uri $(HealthCheckURL)).StatusCode; 
          
if ($result -eq 200) {
   return 0
}
else {
   return $LASTEXITCODE
}
```

# Pipeline integration

The integration of this script in the pipeline is very simple, just adding it as an inline script at the end of the deployment phase.

```yaml
- task: PowerShell@2
      condition: in(variables['BranchName'], 'release', 'dev')
      displayName: Smoke Test
      inputs:
        targetType: 'inline'
        script: |
          $result = (Invoke-WebRequest -Uri $(HealthCheckURL)).StatusCode; 
          
          if ($result -eq 200) {
              return 0
          }
          else {
              return $LASTEXITCODE
          }
```