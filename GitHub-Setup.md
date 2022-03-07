# GitHub Setup

# Creating an Organization in GitHub

Insights Explorer creates new Insights in a configured GitHub organization (`GITHUB_DEFAULT_ORG`).  This org must be configured prior to running Insights Explorer; there is no default value.

If you already have a GitHub organization, you can connect Insights Explorer to it.  Otherwise, you will need to create a new organization.

:dart: _Tip: If you want to try out Insights Explorer, creating a new test organization will make it easier to clean up afterwards instead of using an existing org._

## Prerequisites

- A valid GitHub account

## Steps

The following process is written for GitHub.com, but is applicable for either GitHub.com or GitHub Enterprise Server, although the interface might look slightly different.

1. Open GitHub.com and ensure you are logged in.  In the top right, click on the `+` button and select `New organization`

![Screen Shot 2022-03-07 at 9 50 04 AM](https://user-images.githubusercontent.com/3084806/157057351-c6d8d136-80a5-4a0e-bbb3-c62e072177e4.png)

2. Select a pricing plan for the new organization depending on your needs.  Insights Explorer works with the free option.

3. Fill out the organization form, including a unique name & contact email.

![Screen Shot 2022-03-07 at 9 58 27 AM](https://user-images.githubusercontent.com/3084806/157058939-26dcd559-ba27-4d49-bb41-ba05bdb8a7a8.png)

4. Once the organization is created, you can update the org profile, add additional users, etc.

5. Finally, use the name of the org to configure the `GITHUB_DEFAULT_ORG` environment variable in Insights Explorer.

```
GITHUB_DEFAULT_ORG=insights-explorer-rocks
```

## Additional Information

Two important points about permissions and your new Organization:

1. In order to create a new Insight, a user must be a member of the org with permission to create new repositories.  Insights Explorer uses the Personal Access Token of the logged in user to create repositories, rather than a service account.

2. In order to edit an existing Insight, a user must have write permission to the repository.  This permission can either be inherited from the org, or they can be added as an outside collaborator directly on a repository.