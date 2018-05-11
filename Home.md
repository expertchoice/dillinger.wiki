The mercurial *bisect* command helps you do a "binary search" to find out when a bug was introduced.  You first need to identify two changesets.  The "good" changeset' where the problem doesn't exist and the "bad" changeset where you know the problem occurs.

So let's say you have identified these two changesets:
* good: **a84116fb0fde**
* bad:  **6a7251ad01e5**

Note: In my example I'm using CCI to build the changesets that the bisect command tells me to test.  So I am also using the `-U` option which prevents my working directory from updating to the changeset that bisect is telling me to test.  But if you are testing the code on your machine, you *want* the directory to update so skip this option.

Open up a command prompt and go to your working directory and first do a reset which clears out any bisect sessions in that working directory.

>D:\HgComparion>hg bisect -r

Mark the known **bad** changeset.  

>D:\HgComparion>hg bisect -U -b 6a7251ad01e5

Now mark the *good* changeset and watch what happens:

>D:\HgComparion>hg bisect -U -g a84116fb0fde  

>Testing changeset 27767:b7037d490f7a (971 changesets remaining, ~9 tests)

Bisect is telling you to test `b7037d490f7a`.  So run this on CCI and make a build with this changeset and test it.  It was a "good" test so marked it as such. 

>D:\HgComparion>hg bisect -g -U b7037d490f7a
>Testing changeset 28052:c736a12cb289 (486 changesets remaining, ~8 tests) 

So now you build `c736a12cb289` on CCI and repeat the process:

>D:\HgComparion>hg bisect -U -g c736a12cb289
>Testing changeset 28220:096e041412b0 (243 changesets remaining, ~7 tests)

So now `096e041412b0` needs to be tested.  Keep marking the changesets "good" `-g` or "bad' `-b`.  Keep going until you find out where the problem was introduced!

You may wish to build a spreadsheet to keep track of your changesets as you go:

| Good         | Bad          | Testing      |   |   |
|--------------|--------------|--------------|---|---|
| a84116fb0fde | 6a7251ad01e5 | 7167fdaa9a35 |   |   |
| b7037d490f7a | 3b9f4846f794 |              |   |   |
| c736a12cb289 |              |              |   |   |
| 096e041412b0 |              |              |   |   |		
