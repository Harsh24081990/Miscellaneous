# **Steps to Connect GitHub Repository with Databricks Free Edition**

## **Step 1: Configure GitHub authentication**

1. Log in to your **Databricks Free Edition** account.
2. Click your **Profile icon** (top-right corner).
3. Go to **Settings → Linked accounts**.
4. Click **Add Git credential**.
5. Select **GitHub** as the Git provider.
6. Choose an authentication method:
   - **OAuth / GitHub App (Recommended):** Authorize Databricks to access GitHub.
   - **Personal Access Token (PAT):** Enter your GitHub username and PAT. **(Get it from Github --> user --> setting ---> developer settting -- Personal Access Tokens -- Generate new PAT (Classic) --> Copy the key.)**
7. Click **Save** or complete the authorization process.

## **Step 2: Create a Git folder in Databricks**

1. Navigate to **Workspace** from the left sidebar.
2. Open **Users → Your User Folder**.
3. Click **Create → Git folder**.
4. Enter the GitHub repository URL:
   ```
   https://github.com/<username>/<repository-name>.git
   ```
5. Select **GitHub** as the Git provider if prompted.
6. Specify a Git folder name.
7. Click **Create Git folder**.

Databricks will clone the GitHub repository into your workspace.

## **Step 3: Verify the connection**

1. Open the newly created Git folder.
2. Verify that the repository files and notebooks are visible.
3. Open a notebook and make a small change.
4. Open the **Git** panel.
5. Enter a commit message.
6. Click **Commit & Push**.
7. Verify that the changes appear in GitHub.

## **Step 4: Understand basic Git operations**

| Operation     | Purpose                                  |
| ------------- | ---------------------------------------- |
| Clone         | Copy a GitHub repository into Databricks |
| Pull          | Get the latest changes from GitHub       |
| Commit        | Record code changes locally              |
| Push          | Upload committed changes to GitHub       |
| Create Branch | Create a separate branch for development |
| Switch Branch | Switch between existing Git branches     |

**Important Notes:**

- Git folders were previously called **Repos** in Databricks.
- GitHub OAuth / GitHub App authentication is generally recommended over PAT.
- PAT authentication can be used when OAuth is unavailable.
- Git integration synchronizes source code; it does not automatically deploy notebooks to production.

**Official documentation:** [Databricks Git folders](https://docs.databricks.com/aws/en/repos/git-operations-with-repos?utm_source=chatgpt.com).
