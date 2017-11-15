Since the Github Importer yielded horrendous results for the project we tried to import from SourceForge to Github, causing a difference in commits for some branches as high as about 1200, and at that time I had only rudimentary knowledge of version control systems and the whole rebasing (described in the private wiki here: https://github.com/sbmlteam/team/wiki/Moving-from-SVN-to-Git ) worked good only as long as it did not stumble upon an empty commit message, I did a quick search on the Internet and quickly decided to use git svn for the migration process instead.
  
This guide will display in detail the steps I took for the conversion.
I used a mix between the two methods found here: http://john.albin.net/git/convert-subversion-to-git and here:  
http://www.sailmaker.co.uk/blog/2013/05/05/migrating-from-svn-to-git-preserving-branches-and-tags-3/.  
  
All this was done on Linux, for Windows or Mac some things may differ.  

### 1. Preprocessing, fetching and transforming the repository

Fetch the repository from Sourcefore and in your local SVN-Repository run: 

    svn log -q | awk -F '|' '/^r/ {sub("^ ", "", $2); sub(" $", "", $2); print $2" = "$2" <"$2">"}' | sort -u > authors-transform.txt

This will produce a file authors-transform.txt, in which you will find the name of each contributor in the form of

	authorname = authorname <authorname>

where the first entry is the SourceForge username, the second entry is the Github username and the third entry the Github email - you will need a valid Github email and username for each of the contributors you want to be listed in Github. You need to edit this file accordingly.  
For Contributors who don't have a Github account I used their full name as Github username and their SourceForge username in the email field. Because the conversion process stops, when it encounters a contributor name it cannot map to a non-empty string, you should always put something into the Github username field.  
Don't leave the email field empty either, as you can add people retroactively to the project - when they get a Github account - using the email as an identifier for the process described here: https://help.github.com/articles/changing-author-info/  
  
Next create an empty directory for the project you want to migrate, e.g. ./migration. Put your authors-transform.txt into it and fetch the project from SourceForge with (in our case):  

    git svn clone http://svn.code.sf.net/p/jsbml/code --no-metadata -A authors-transform.txt --stdlayout --prefix=svn/

This is the most time consuming step, taking roughly in between 45 min and 1:30h, depending on your machine, for our project with 2513 commits in total. It initialises the git repository and recreates the whole project from your commit-history, which might lead to deleted branches reappearing in your local repository.  
  
You don't necessarily need the --prefix option, it only adds the designated prefix to your remotes, before the actual branchname.

- --no-metadata omits the svn-id from your commits.  
- --stdlayout assumes your svn-project has a layout with the folders branches, tags and trunk. Depending on your project layout you might 
need to adjust this  
- -A authors-transform.txt uses the file you created to map the authors to their Github counterparts.  
  
Should the conversion process stop somewhere, you need to restart the whole svn clone operation in a clean environment for it to finish correctly, as restarting from the point it aborted is bugged at the moment.  
The process removes the URL, ID and REV information from your files. (Any way to keep it? Not using --no-metadata did not do the trick)  
For commits mapped to items no longer present in your project, the respective commits might be added to each branch containing commits in the range of those affected, e.g. branch a and b contain commits in the range of r50 to r100. Branch c, that was deleted, contained commits r96, r97, 98r, not present in a and b, thus branch a and b will contain the commits r96, r97, r98.   
  
Depending on the arguments you use for git svn clone, empty directories in your repository might be deleted.  

Addendum: For big repositories with a large amount of branches, --no-metadata should be ommited, as failures during conversion might cause data loss in the finished repository

### 2. Compare your commits

Now that you have your converted local repository, you might want to check your commits.  
Create a commit log from your svn repository with svn log and one from the repository you created, using git svn log. git log will also work on your second repository, but as the contents of the logs created with git log and git svn log are equivalent and since git svn uses the svn revision numbers in contrast to git log using commit hashes, comparing them this way is easier.  
For this purpose I wrote a short python script to strip the respective logs of everything, but the revision numbers and then used diff to compare them.  
Diffing both complete logs doesn't work, because git svn adds a newline to each commit, so each commit would be listed.  
Since git svn stripped all files of the information regarding ID, URL and REV, neither zipping the branches and generating a hash over the respective zip-file for comparison, nor recurively diffing over all files in the respective branches worked.  
I compared some files, mainly in the master branch, to make sure they were the same in all remaining aspects and based on the small difference in size  and thus trusting, that the recreation from the commit history worked, I went on ahead with the next step.

### 3. Adding branches and tags

If you check your repository with git branch , you will notice, there ist only the master branch and all other branches are remotes.  
To remedy this situation I used the following short piece of .sh script:  

	for branch in `git branch -r | grep "branches/" | sed 's/ branches\///'`; do
  		git branch $branch refs/remotes/$branch
	done

and for the tags:  

	for tag in `git branch -r | grep "tags/" | sed 's/ tags\///'`; do
		git tag -a -m"Converting SVN tags" $tag refs/remotes/$tag
	done

You now need to remove the branches you don't need - those recreated from the commit history, but abandonded long since - with git branch -D <branchname>.  
You might then push your branches to Github using:  

	git remote add origin <github-repository-url>
	git push --prune --all

--prune makes sure, you only push your local branches and not any remotes.  
  
You need to push the tags separately and might want to use the following bit of script, so the tag-date corresponds to the actual creation date and not the push date:  

	git tag -l | while read -r tag ; do COMMIT_HASH=$(git rev-list -1 $tag) && GIT_COMMITTER_DATE="$(git show $COMMIT_HASH --format=%aD | head -1)" git tag -a -f 		$tag -m"$tag" $COMMIT_HASH ; done && git push --tags --force


If you have more than one commit pointing to a tag, the date will be set to the last commit regarding the tag,  
to remedy this situation use: 

	git checkout tag-name
	git log --after="year-month-day hour:minutes" --before="year-month-day hour:minutes"

find the commit hash corresponding to the commit the tag should link to and  

	git checkout commit
	GIT_COMMITER_DATE="$(git show --format=%aD | head -1)" git tag -a -f tag-name -m"Tag message"

now your tag should point to the right commit. Rerun "git tag -l | ...". Do this where needed and you should be done. You need to push --force the tags, if you already have pushed them, otherwise nothing happens.

### 4. Migrating the issue tracker:

Migrating the issue tracker from SourceForge requires you to use the issue-import API documented here:  
https://gist.github.com/jonmagic/5282384165e0f86ef105,  although this is cumbersome, because you would need to import each issue separatly.Therefore I used a script I found on GitHub (https://github.com/cmungall/gosf2github) that lets you import your whole  issue tracker, albeit with some caveats:  

- Due to Github's nature, all comments on all issues will have the pusher as creator, though the real svn-username for the initial report will be added as "Reported by:" and for all following comments as "Original comment by:" 

- Github does not allow the deletion of issues, so do this as early as possible after pushing the repository, so you can reupload the repository, if something goes wrong

- If you have multiple trackers in SourceForge e.g. one for bugs and one for feature-requests, you need to decide on the sequence of those, as there is no such separation in Github, only tags

- All SourceForge contributors that were owners of an issue must also be part of the project or be mapped to nobody (explanation further down)


You need an project administrator to fetch you the json files for the issue tracker from SourceForge.  
Next, run the script (in our case):  
 
    perl gosf2github.pl -u authors-transform.json -c collab.json -r sbmlteam/jsbml -t yourAuthorizationToken  -a dummyUser -l yourLabel  yourLabel-tracker.json

Where  

  - authors-transform.json is a modified authors-transform.txt, with all contributors without Github set to nobody - for the exact file layout see the gosf2github page
  - collab.json is a file with all project collaborators on Github - instruction on how to create this is also on the gosf2github page
  - -r is your project on Github
  - -a is the default contributor all entries with nobody as owner are mapped to - if not a contributor or left empty all issues with nobody as owner will not be pushed!
  - -l is bug/feature-request/etc.
  - yourLabel-tracker.json is the respective json file you acquired from SourceForge

### 5. General remarks:

#### a)

As I was finalizing this guide and retracing some steps, some further issues arose:  

- I was getting an error: "The XML response contains invalid XML: Malformed XML" for a few specific commits, while using git svn clone, about half the time.
- git svn log does not work anymore on the converted project

This never happenened during the initial migration process and might be associated to SourceForge not allowing me to view the project code any longer.

#### b)

The main problem with migrating a project to Github is the inability to push to Github as a different user. 
When you want something to be attributed to the right contributor - which is relevant for the tags and the issue tracker part of this guide - you have to make those people do the respective push, which might be impossible for really big projects.
Also, Github really needs a native way for the import of an issue tracker as whole.



### 6. Addendum:

The script to extract the revision numbers from svn log and git svn log;
takes the file path as argument and prints to stdout:

    #!/user/bin/env python

    import sys
    import os 

    def read(log):
        revisions=''
        for line in log:
            if line.startswith('r') and line[1].isdigit():
                words = line.split()
                revisions += (words[0])	+'\n'
        print(revisions)
			
	
    def main(args):
        if len(args) != 2:
            print('Usage: One Argument - the file pathh')
            sys.exit() 
        logFile = open(args[1],'r')
        log = logFile.readlines()
        logFile.close()
        read(log)

    if __name__ == '__main__':
        main(sys.argv)
