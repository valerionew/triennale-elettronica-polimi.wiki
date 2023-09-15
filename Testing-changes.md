You have two options:

- Make a pull request and see immediately the changes via the preview page built by Netlify bot in the pull request page (Netlify bot does not work on your fork). See [here](https://github.com/valerionew/triennale-elettronica-polimi/pull/34) for example.

- Clone the repo and via the `hugo server` command in the repo test the webpage in your localhost (for experts).

While [Netlify](https://www.netlify.com/) is excellent and suits our current use case with its free tier, it's important to be mindful of the fact that the free tier provides only 300 minutes of build time. Therefore, if you possess expertise, it's advisable to conduct testing on your local machine, enabling those who are less experienced to utilize the preview deploy link.

Additionally, if you wish to avoid triggering a preview deploy, you should include `[skip netlify]` or `[skip ci]` in the pull request title, or in the commit message if you are a collaborator. This information can be found in the [Netlify documentation](https://docs.netlify.com/site-deploys/manage-deploys/#skip-a-deploy).

<br>