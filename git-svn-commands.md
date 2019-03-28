# Overview

| Command                                                                                         | Has optional arguments              | Supported by GitExtensions.SVN     | Notes |
| ----------------------------------------------------------------------------------------------- | :---------------------------------: | ---------------------------------- | ----- |
| [init](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-eminitem)                     | [yes](git-svn-commands#init)        | planned (see [#2](../../issues/2)) |
| [fetch](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emfetchem)                   | [yes](git-svn-commands#fetch)       | planned (see [#1](../../issues/1)) |
| [clone](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emcloneem)                   | [yes](git-svn-commands#clone)       | planned (see [#2](../../issues/2)) | Runs `init` and `fetch`.  It accepts all arguments that the `init` and `fetch` commands accept; with the exception of `--fetch-all` and `--parent`.
| [rebase](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emrebaseem)                 | [yes](git-svn-commands#rebase)      | planned (see [#1](../../issues/1)) |
| [dcommit](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emdcommitem)               | [yes](git-svn-commands#dcommit)     | planned (see [#1](../../issues/1)) |
| [branch](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-embranchem)                 | [yes](git-svn-commands#branch)      |                                    |
| [tag](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emtagem)                       | -                                   | not planned ([ask for it](../../issues/new)) | This is a shorthand for `branch -t`.
| [log](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emlogem)                       | [yes](git-svn-commands#log)         |                                    |
| [blame](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emblameem)                   | [yes](git-svn-commands#blame)       |                                    |
| [find-rev](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emfind-revem)             | [yes](git-svn-commands#find-rev)    |                                    |
| [set-tree](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emset-treeem)             | -                                   | not planned ([ask for it](../../issues/new)) | You should consider using dcommit instead of this command.
| [create-ignore](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emcreate-ignoreem)   | -                                   |                                    |
| [show-ignore](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emshow-ignoreem)       | -                                   |                                    |
| [mkdirs](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emmkdirsem)                 | -                                   |                                    |
| [commit-diff](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emcommit-diffem)       | [yes](git-svn-commands#commit-diff) |                                    |
| [info](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-eminfoem)                     | -                                   | planned (see [#9](../../issues/9)) |
| [proplist](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emproplistem)             | -                                   |                                    |
| [propget](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-empropgetem)               | -                                   |                                    |
| [propset](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-empropsetem)               | -                                   |                                    |
| [show-externals](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emshow-externalsem) | -                                   |                                    |
| [gc](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emgcem)                         | -                                   |                                    |
| [reset](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt-emresetem)                   | [yes](git-svn-commands#reset)       |                                    |



# init

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--trunk=<trunk_subdir>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--Tlttrunksubdirgt)            [`-T<trunk_subdir>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--Tlttrunksubdirgt)
[`--tags=<tags_subdir>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--tlttagssubdirgt)               [`-t<tags_subdir>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--tlttagssubdirgt)
[`--branches=<branches_subdir>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--bltbranchessubdirgt)   [`-b<branches_subdir>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--bltbranchessubdirgt)
[`--stdlayout`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--s)                                      [`-s`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--s)
[`--no-metadata`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---no-metadata)
[`--use-svm-props`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---use-svm-props)
[`--use-svnsync-props`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---use-svnsync-props)
[`--rewrite-root=<URL>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---rewrite-rootltURLgt)
[`--rewrite-uuid=<UUID>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---rewrite-uuidltUUIDgt)
[`--username=<user>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---usernameltusergt)
[`--prefix=<prefix>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---prefixltprefixgt)
[`--ignore-refs=<regex>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---ignore-refsltregexgt)
[`--ignore-paths=<regex>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---ignore-pathsltregexgt)
[`--include-paths=<regex>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---include-pathsltregexgt)
[`--no-minimize-url`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---no-minimize-url)



# fetch

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--localtime`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---localtime)                          | not planned (see [#1](../../issues/1))
[`--parent`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---parent)                                | not planned (see [#1](../../issues/1))
[`--ignore-refs=<regex>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---ignore-refsltregexgt)     | not planned (see [#1](../../issues/1))
[`--ignore-paths=<regex>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---ignore-pathsltregexgt)   | not planned (see [#1](../../issues/1))
[`--include-paths=<regex>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---include-pathsltregexgt) | not planned (see [#1](../../issues/1))
[`--log-window-size=<n>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---log-window-sizeltngt)     | not planned (see [#1](../../issues/1))



# clone

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--preserve-empty-dirs`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---preserve-empty-dirs)
[`--placeholder-filename=<filename>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---placeholder-filenameltfilenamegt)



# rebase

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--local`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--l)   [`-l`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--l) | not planned (see [#1](../../issues/1))



# dcommit

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--no-rebase`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---no-rebase)                          | not planned (see [#1](../../issues/1))
[`--commit-url <URL>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---commit-urlltURLgt)           | not planned (see [#1](../../issues/1))
[`--mergeinfo=<mergeinfo>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---mergeinfoltmergeinfogt) | not planned (see [#1](../../issues/1))
[`--interactive`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---interactive)                      | not planned (see [#1](../../issues/1))



# branch

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--message`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--m)                      [`-m`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--m)
[`--tag`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--t)                          [`-t`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--t)
[`--destination=<path>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--dltpathgt)   [`-d<path>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--dltpathgt)
[`--username`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---username)
[`--commit-url`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---commit-url)
[`--parents`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---parents)



# log

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--revision=<n>[:<n>]`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--rltngtltngt)   [`-r <n>[:<n>]`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--rltngtltngt)
[`--verbose`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--v)                        [`-v`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--v)
[`--limit=<n>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---limitltngt)
[`--incremental`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---incremental)
[`--show-commit`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---show-commit)
[`--oneline`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---oneline)



# blame

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--git-format`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt---git-format)



# find-rev

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--before`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--B)   [`-B`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--B)
[`--after`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--A)    [`-A`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--A)



# commit-diff

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--message=<msg>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--mltmsggt)          [`-m <msg>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--mltmsggt)
[`--file=<filename>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--Fltfilenamegt)   [`-F <filename>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--Fltfilenamegt)



# reset

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--revision=<n>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--rltngt)   [`-r <n>`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--rltngt)
[`--parent`](https://git-scm.com/docs/git-svn#Documentation/git-svn.txt--p)