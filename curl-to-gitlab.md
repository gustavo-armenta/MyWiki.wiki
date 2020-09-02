```

$project='9855'
$triggerToken='a6c01e8fe335a7f9a4277ea1def25e'
$accessToken='qAabTzzv-57RQ9Ruxkt4'

# trigger pipeline
$json=curl.exe `
 --header "PRIVATE-TOKEN: $accessToken" `
 --header "Content-Type: application/json" `
 --request POST `
 --data '{"ref":"master", "variables":[ {"key":"action","value":"createInstance"}, {"key":"ddo10_CreateInstanceConfig","value":"datadevops"}, {"key":"ddo20_operatingSystem","value":"linux"}, {"key":"ddo30_tsVersionId","value":"latest"}, {"key":"ddo40_afterScript","value":"tsm-dataAppServices"}, {"key":"ddo50_authType","value":"Local"} ]}' `
 https://gitlab.tableausoftware.com/api/v4/projects/$project/pipeline

# trigger pipeline
$json=curl.exe `
 --request POST `
 --form token=$triggerToken `
 --form ref=master `
 --form "variables[action]=createInstance" `
 --form "variables[ddo10_CreateInstanceConfig]=datadevops" `
 --form "variables[ddo20_operatingSystem]=linux" `
 --form "variables[ddo30_tsVersionId]=latest" `
 --form "variables[ddo40_afterScript]=tsm-dataAppServices" `
 --form "variables[ddo50_authType]=Local" `
 https://gitlab.tableausoftware.com/api/v4/projects/$project/trigger/pipeline
$response=ConvertFrom-Json -InputObject $json
$pipeline=$response.id
$pipeline

# wait for response.status=success
$json=curl.exe `
 --header "PRIVATE-TOKEN: $accessToken" `
 --request GET `
 https://gitlab.tableausoftware.com/api/v4/projects/$project/pipelines/$pipeline
$response=ConvertFrom-Json -InputObject $json
$response.status

# get the job id
$json=curl.exe `
 --header "PRIVATE-TOKEN: $accessToken" `
 --request GET `
 https://gitlab.tableausoftware.com/api/v4/projects/$project/pipelines/$pipeline/jobs
$response=ConvertFrom-Json -InputObject $json
$job=$response.id
$job

# get one artifact file
$filename='output.json'
curl.exe `
 --header "PRIVATE-TOKEN: $accessToken" `
 --output $filename `
 https://gitlab.tableausoftware.com/api/v4/projects/$project/jobs/$job/artifacts/$filename
$json=Get-Content -Path .\output.json
$response=ConvertFrom-Json -InputObject $json
$response

# get a zip file with all the artifacts in the job
$json=curl.exe `
 --header "PRIVATE-TOKEN: $accessToken" `
 --output artifacts.zip `
 https://gitlab.tableausoftware.com/api/v4/projects/$project/jobs/$job/artifacts

```