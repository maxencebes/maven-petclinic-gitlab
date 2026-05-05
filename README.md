
requirements:
- JFrog CLI
- unzip (for audit)

Environment variables
- ARTIFACTORY_VIRTUAL_RELEASE_REPO
- ARTIFACTORY_VIRTUAL_SNAPSHOT_REPO
- JF_ACCESS_TOKEN
- JF_URL
- PROJECT_KEY
- USER_TOKEN (might not be required)

Upload Analyzer to a generic repository

    jf rt upload \
    "analyzerManager.zip" \
    "maxence-cli-releases/xsc-gen-exe-analyzer-manager-local/v1/1.31.1/linux-amd64/analyzerManager.zip"
    20:09:10 [🔵Info] Log path: /Users/maxencebesnard/.jfrog/logs/jfrog-cli.2026-05-05.20-09-10.88341.log

Add this environment variable

JFROG_CLI_RELEASES_REPO: "<SERVER_ID>/<REPO_NAME>"
