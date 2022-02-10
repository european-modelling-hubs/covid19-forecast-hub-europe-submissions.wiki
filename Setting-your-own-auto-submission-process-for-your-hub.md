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

2. Create an action 

