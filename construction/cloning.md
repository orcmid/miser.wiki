These Wiki GitHub pages are a separate sub-project of `orcmid/miser`, named `orcmid/miser.wiki`.  It is cloned to my local PC and can be edited and pages created at that location.  There are a few matters to understand for operation of the Wiki and authoring and publishing from a PC-located clone.

I am having difficulty cloning the wiki, however.  The GitHub Windows client does not see anything to clone.  I have not found any way to have a clone of the wiki and be able to edit locally on my PC.  I can understand why that could be problematic, because of edit collisions.  I can't understand why it is indicated that the Wiki can be so edited.

The value of the wiki, for me, is its more-casual usability and also the existence of Page History rather than what happens to make the project docs/ folder work.  It is the combination that is useful.

I am moderately happy to have docs/ and also issues.  Still, the Wiki, with off-line editing, seems valuable.  I need to understand what the hangup is.  Perhaps GitHub documentation is out of date?

## Successful Cloning via Command Line

The GitHub help files specify the URL to use when cloning a wiki.  I did that
and the cloning happened into a folder I create alongside my existing GitHub
clones.

I learned I cannot do this within the GitHub Windows client.  It indicates
that the repository does not exist.

I can register the cloned repository as an existing repository with GitHub.
It will recognize changes and allow me to make commits to that local clone.
Attempts to push simply fail.  There is no message yet nothing happens.

Thanks to Stack Overflow, I found a way to do a manual Git Push that appears
to have succeeded.  The advice was at https://stackoverflow.com/questions/10573957/pushing-from-local-repository-to-github-hosted-remote

## Subfolders in GitHub Wikis

In my local editing of `miser.wiki`, I created a subfolder, `construction/`, on the basis that pages that have their own assets need to be in a subfolder and companion with their unique assets.

This worked locally, and the GitHub client aided me in making commits.  When I
did the command-line `git push origin master` I was asked to log in to GitHub
and also provide my (Microsoft) Authenticator code.  That all worked.

Basically, the GitHub client does not recognize that the clone I created with
the command line is under `orcmid` on GitHub.  It still won't push, although
it will commit.  I can continue to push using the command line, and I don't
have to go through the logon ritual again.  I need to make it handier to do
the push.  I can do that.

Another peculiarity of GitHub project wikis is there is no repository view of
the wiki on GitHub, so I can't see into subfolders.  This could be weird.

I must now see how cross-referencing of pages works and what the MarkDown
counterparts are.  I want to reach into the `construction/` subfolder and also
include images in pages.  I would like to have the specialized construction
topic be there and not at the Home level.  We'll see.

I meant for the Wiki to be farely casual, but I thought construction management
needed to be documented on the Wiki.  I guess I could document it on `docs/`
where things are already more formal and it takes a pull request for others
to contribute.  I am will to open the wiki a bit more generously, so long as
it doesn't create a serious curation problem.

Let's see how we are doing so far.
