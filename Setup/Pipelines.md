We have a main pipeline which is responsible for the automated testing and deployment of the project. The environment is the latest version of Windows.

Variables:
- **ProjectDir**: location of the `.sln` file of the solution.
- **BranchName**: Name of the branch the pipeline is launched on without the prefix.
- **ArtifactName**: Name of the artifact.
- **WSproductName**: Name of the product in WhiteSource.
- **WSprojectName**: Name of the project in WhiteSource.
- **SQprojectName**: Name of the project in SonarQube.
- **APIGetURL**: URL to be used in the Smoke Test.

Plus, the variables available on the pipeline libraries are added onto the yaml file.

The pipeline is stored in different repos which they are accessed through checkout of the other repos:

- Adding the dependencies.

```yaml
resources:
  repositories:
    - repository: TestAutomation
      type : git
      name : U4ERP/U4ERP.TestAutomation
      ref : dev
```


The pipeline consists of the next jobs:

- **.NET installing**: where the pipeline installs .NET on the environment where the project is going to be run.
```yaml
- task: UseDotNet@2
      displayName: 'Installing .NET'
      inputs:
        packageType: 'sdk'
        version: '6.x'
        includePreviewVersions: false
```

- **Dependency installing/restoring**: where the pipeline installs the dependencies which the project needs for its correct functioning.
```yaml
- task: DotNetCoreCLI@2
      displayName: '.NET restore'
      inputs:
        command: 'restore'
        projects: $(ProjectDir)
        feedsToUse: 'select'
```
- **Building**: where the project is compiled producing the corresponding binaries.
```yaml
- task: DotNetCoreCLI@2
      displayName: '.NET build'
      inputs:
        command: 'build'
        projects: $(ProjectDir)
```
- **Testing**: where the test project is run and the output is output on DevOps.
```yaml
- task: DotNetCoreCLI@2
      displayName: '.NET test'
      inputs:
        command: 'test'
        projects: $(ProjectDir)
        arguments: '--collect "XPlat Code coverage"'
        testRunTitle: 'Unit tests'
        workingDirectory: '$(Build.SourcesDirectory)/$(Build.Repository.Name)'
```
- **Publishing**: where the .NET compiler collects the necessary files to prepare them to be published as an artifact ready for deployment.
```yaml
- task: VSBuild@1
      inputs:
        solution: '$(ProjectDir)'
        vsVersion: '17.0'
        msbuildArgs: '/p:DeployOnBuild=true /p:WebPublishMethod=Package /p:PackageAsSingleFile=true /p:SkipInvalidConfigurations=true /p:publishUrl="$(Build.ArtifactStagingDirectory)\\"'
        platform: 'any cpu'
        configuration: 'Release'
```

- **Publishing the Artifact**: where Azure DevOps takes the previous set of files and publishes it as an artifact on the cloud.
```yaml
- task: PublishPipelineArtifact@1
      displayName: 'Publish Artifact'
      inputs:
        targetPath: '$(Build.ArtifactStagingDirectory)'
        artifact: $(ArtifactName)
        publishLocation: 'pipeline'
```

- **Deployment**: where the project is uploaded to the Web Service and started so it can be used right away. It's important to take in mind that the .
```yaml
- task: AzureRmWebAppDeployment@4
      condition: in(variables['BranchName'], 'release', 'dev')
      displayName: 'Deployment to App Service'
      inputs:
        ConnectionType: 'AzureRM'
        azureSubscription: 'U4Academy-LaserSausagesTeam'
        appType: 'webApp'
        WebAppName: 'lasersausages'
        deployToSlotOrASE: true
        ResourceGroupName: 'U4Academy-LaserSausages-rg'
        SlotName: '$(SlotName)'
        packageForLinux: $(Pipeline.Workspace)/**/$(ArtifactName).zip
        enableCustomDeployment: true
        DeploymentType: 'webDeploy'
```