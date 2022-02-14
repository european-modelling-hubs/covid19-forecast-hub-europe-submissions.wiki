If you are the maintainer of a forecast or scenario hub, here are the instructions to replicate this system in your own hub:

## Repository settings

For the auto-submission process to work, it is necessary that the present repository (here [`covid19-forecast-hub-europe-submissions`](https://github.com/covid19-forecast-hub-europe/covid19-forecast-hub-europe-submissions)) has write access to the main hub repo (here [`covid19-forecast-hub-europe`](https://github.com/covid19-forecast-hub-europe/covid19-forecast-hub-europe)).

This is achieved by:

1. [creating a GitHub Personal Access Token (PAT)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) from a GitHub account with write permission to the main hub repo (here [`covid19-forecast-hub-europe`](https://github.com/covid19-forecast-hub-europe/covid19-forecast-hub-europe))
1. [adding this PAT to the secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets) of the auto-submissions repo (here [`covid19-forecast-hub-europe-submissions`](https://github.com/covid19-forecast-hub-europe/covid19-forecast-hub-europe-submissions))

In our case, we named this secret `FORECASTHUB_TOKEN` and you can see it used in [our workflows](https://github.com/covid19-forecast-hub-europe/covid19-forecast-hub-europe-submissions/tree/main/.github/workflows) (this will be detailed later in this tutorial).

## Adding a new model

To add a new model, you need to:

0. (Optional: Review the repository you are going to include as it could potentially include malicious code)
1. [Add it as a git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) of the auto-submissions repo under the `models/` folder:

```
git submodule add <git@github.com:...> models
```

(replace `<git@github.com:...>` by the cloning URL of the repo)

2. Create an action based on the follow template

```
name: "epinow2"
on:
  workflow_dispatch:
  schedule:
    - cron: "0 13 * * 1"

jobs:
  generate-forecasts:
    runs-on: ubuntu-20.04
    steps:
    - uses: actions/checkout@v2
      with:
        submodules: true
        
    - name: Generate forecasts
      working-directory: models/${{ github.workflow }}
      run: |
        bash main.sh
      
    - uses: actions/upload-artifact@v2
      with:
        name: ${{ github.workflow }}
        retention-days: 5
        path: models/${{ github.workflow }}/data-processed/**

  upload-forecasts:
    needs: generate-forecasts
    runs-on: ubuntu-20.04

    steps:
    - uses: actions/checkout@v2
      with: 
        repository: 'covid19-forecast-hub-europe/covid19-forecast-hub-europe'
        token: ${{ secrets.FORECASTHUB_TOKEN }}
    
    - uses: actions/download-artifact@v2
      with:
        name: ${{ github.workflow }}
        path: data-processed
        
    - uses: peter-evans/create-pull-request@67df31e08a133c6a77008b89689677067fef169e
      id: cpr
      with:
        token: ${{ secrets.FORECASTHUB_TOKEN }}
        commit-message: ${{ github.workflow }}'s automated submission
        branch: ${{ github.workflow }}
        title: ${{ github.workflow }}'s automated submission
        body: Automated submission for @seabbs via https://github.com/epiforecasts/covid19-forecast-hub-europe-submissions
        delete-branch: true

    - name: Check outputs
      run: |
        echo "Pull Request Number - ${{ steps.cpr.outputs.pull-request-number }}"
        echo "Pull Request URL - ${{ steps.cpr.outputs.pull-request-url }}"
```

You need to customize some lines from this template. We recommend you paste it in a text editor displaying line numbers. You need to change:

- L1: the name of the model being submitted. This must be the same name as the folder containing the git submodule.
- L5: the time (UTC) when this workflow should run
- L18: the name (and language) of the script generating / importing the forecasts
- L33: the name of the main hub repo
- L34 & L44: the name of the GitHub PAT with write access to the main hub repo
- L48: the message of your pull request

All the rest is automated!
