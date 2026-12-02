# GitHub repository setup

Configure the portfolio repository to use this content repository in its `production` environment (see [content repository setup](https://github.com/MouadBourbian/Portfolio/blob/main/docs/content-repository.md)). Ensure the portfolio's `production.yml` supports `workflow_dispatch` and both repositories use `main` as their default branch.

## Production configuration

In the content repository, go to **Settings > Secrets and variables > Actions**. Add the following under **Repository variables**.

| Variable             | Required                        | Description                                      | Default |
| -------------------- | ------------------------------- | ------------------------------------------------ | ------- |
| `PORTFOLIO_DEPLOY`   | No                              | Set to `true` to trigger production deployments. | `false` |
| `PORTFOLIO_REPO_URL` | Yes: If `PORTFOLIO_DEPLOY=true` | GitHub HTTPS URL of the portfolio repository.    | –       |

Add the following under **Repository secrets**.

| Variable                 | Required                        | Description                                                                               | Default |
| ------------------------ | ------------------------------- | ----------------------------------------------------------------------------------------- | ------- |
| `PORTFOLIO_DEPLOY_TOKEN` | Yes: If `PORTFOLIO_DEPLOY=true` | Fine-grained GitHub token with Read and write Actions access to the portfolio repository. | –       |

No GitHub environment or Vercel credentials are required in the content repository.

## Create a deployment token

1. In your GitHub account, go to **Settings > Developer settings > Personal access tokens > Fine-grained tokens** and select **Generate new token**.
2. Enter a token name, choose an expiration, and select the owner of the portfolio repository as the **Resource owner**.
3. Under **Repository access**, choose **Only select repositories** and select the portfolio repository.
4. Under **Repository permissions**, set **Actions** to **Read and write**. GitHub adds **Metadata** access automatically.
5. Generate the token and save it as the `PORTFOLIO_DEPLOY_TOKEN` secret.
6. Go to **Actions > Production > Run workflow**, select `main`, and run the workflow to deploy the current content.

See [Fine-grained personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token).

## Workflow triggers

| Workflow                                          | Trigger                                 | What runs                                                     |
| ------------------------------------------------- | --------------------------------------- | ------------------------------------------------------------- |
| [Production](../.github/workflows/production.yml) | Pushes to `main`; manual runs on `main` | Triggers the production workflow in the portfolio repository. |

To publish changes, push them to `main`. The portfolio repository clones the current default branch of the content repository during deployment.
