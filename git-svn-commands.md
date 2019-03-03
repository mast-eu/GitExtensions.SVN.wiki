# Overview

| Command                                                                       | Has optional arguments              | Supported by GitExtensions.SVN       | Notes |
| ----------------------------------------------------------------------------- | :---------------------------------: | ------------------------------------ | ----- |
| [init](https://git-scm.com/docs/git-svn#git-svn-eminitem)                     | [yes](git-svn-commands#init)        | planned for v1.0 (some arguments)    |
| [fetch](https://git-scm.com/docs/git-svn#git-svn-emfetchem)                   | [yes](git-svn-commands#fetch)       | planned for v0.1 (without arguments) |
| [clone](https://git-scm.com/docs/git-svn#git-svn-emcloneem)                   | [yes](git-svn-commands#clone)       | planned for v1.0 (some arguments)    | Runs `init` and `fetch`.  It accepts all arguments that the `init` and `fetch` commands accept; with the exception of `--fetch-all` and `--parent`.
| [rebase](https://git-scm.com/docs/git-svn#git-svn-emrebaseem)                 | [yes](git-svn-commands#rebase)      | planned for v0.1 (without arguments) |
| [dcommit](https://git-scm.com/docs/git-svn#git-svn-emdcommitem)               | [yes](git-svn-commands#dcommit)     | planned for v0.1 (without arguments) |
| [branch](https://git-scm.com/docs/git-svn#git-svn-embranchem)                 | [yes](git-svn-commands#branch)      |                                      |
| [tag](https://git-scm.com/docs/git-svn#git-svn-emtagem)                       | -                                   |                                      | This is a shorthand for `branch -t`.
| [log](https://git-scm.com/docs/git-svn#git-svn-emlogem)                       | [yes](git-svn-commands#log)         |                                      |
| [blame](https://git-scm.com/docs/git-svn#git-svn-emblameem)                   | [yes](git-svn-commands#blame)       |                                      |
| [find-rev](https://git-scm.com/docs/git-svn#git-svn-emfind-revem)             | [yes](git-svn-commands#find-rev)    |                                      |
| [set-tree](https://git-scm.com/docs/git-svn#git-svn-emset-treeem)             | -                                   |  not planned(*)                      | You should consider using dcommit instead of this command.
| [create-ignore](https://git-scm.com/docs/git-svn#git-svn-emcreate-ignoreem)   | -                                   |                                      |
| [show-ignore](https://git-scm.com/docs/git-svn#git-svn-emshow-ignoreem)       | -                                   |                                      |
| [mkdirs](https://git-scm.com/docs/git-svn#git-svn-emmkdirsem)                 | -                                   |                                      |
| [commit-diff](https://git-scm.com/docs/git-svn#git-svn-emcommit-diffem)       | [yes](git-svn-commands#commit-diff) |                                      |
| [info](https://git-scm.com/docs/git-svn#git-svn-eminfoem)                     | -                                   |                                      |
| [proplist](https://git-scm.com/docs/git-svn#git-svn-emproplistem)             | -                                   |                                      |
| [propget](https://git-scm.com/docs/git-svn#git-svn-empropgetem)               | -                                   |                                      |
| [propset](https://git-scm.com/docs/git-svn#git-svn-empropsetem)               | -                                   |                                      |
| [show-externals](https://git-scm.com/docs/git-svn#git-svn-emshow-externalsem) | -                                   |                                      |
| [gc](https://git-scm.com/docs/git-svn#git-svn-emgcem)                         | -                                   |                                      |
| [reset](https://git-scm.com/docs/git-svn#git-svn-emresetem)                   | [yes](git-svn-commands#reset)       |                                      |



# init

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--trunk=<trunk_subdir>`](https://git-scm.com/docs/git-svn#git-svn--Tlttrunksubdirgt)            [`-T<trunk_subdir>`](https://git-scm.com/docs/git-svn#git-svn--Tlttrunksubdirgt)
[`--tags=<tags_subdir>`](https://git-scm.com/docs/git-svn#git-svn--tlttagssubdirgt)               [`-t<tags_subdir>`](https://git-scm.com/docs/git-svn#git-svn--tlttagssubdirgt)
[`--branches=<branches_subdir>`](https://git-scm.com/docs/git-svn#git-svn--bltbranchessubdirgt)   [`-b<branches_subdir>`](https://git-scm.com/docs/git-svn#git-svn--bltbranchessubdirgt)
[`--stdlayout`](https://git-scm.com/docs/git-svn#git-svn--s)                                      [`-s`](https://git-scm.com/docs/git-svn#git-svn--s)
[`--no-metadata`](https://git-scm.com/docs/git-svn#git-svn---no-metadata)
[`--use-svm-props`](https://git-scm.com/docs/git-svn#git-svn---use-svm-props)
[`--use-svnsync-props`](https://git-scm.com/docs/git-svn#git-svn---use-svnsync-props)
[`--rewrite-root=<URL>`](https://git-scm.com/docs/git-svn#git-svn---rewrite-rootltURLgt)
[`--rewrite-uuid=<UUID>`](https://git-scm.com/docs/git-svn#git-svn---rewrite-uuidltUUIDgt)
[`--username=<user>`](https://git-scm.com/docs/git-svn#git-svn---usernameltusergt)
[`--prefix=<prefix>`](https://git-scm.com/docs/git-svn#git-svn---prefixltprefixgt)
[`--ignore-refs=<regex>`](https://git-scm.com/docs/git-svn#git-svn---ignore-refsltregexgt)
[`--ignore-paths=<regex>`](https://git-scm.com/docs/git-svn#git-svn---ignore-pathsltregexgt)
[`--include-paths=<regex>`](https://git-scm.com/docs/git-svn#git-svn---include-pathsltregexgt)
[`--no-minimize-url`](https://git-scm.com/docs/git-svn#git-svn---no-minimize-url)



# fetch

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--localtime`](https://git-scm.com/docs/git-svn#git-svn---localtime) | not planned(*)
[`--parent`](https://git-scm.com/docs/git-svn#git-svn---parent) | not planned(*)
[`--ignore-refs=<regex>`](https://git-scm.com/docs/git-svn#git-svn---ignore-refsltregexgt) | not planned(*)
[`--ignore-paths=<regex>`](https://git-scm.com/docs/git-svn#git-svn---ignore-pathsltregexgt) | not planned(*)
[`--include-paths=<regex>`](https://git-scm.com/docs/git-svn#git-svn---include-pathsltregexgt) | not planned(*)
[`--log-window-size=<n>`](https://git-scm.com/docs/git-svn#git-svn---log-window-sizeltngt) | not planned(*)



# clone

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--preserve-empty-dirs`](https://git-scm.com/docs/git-svn#git-svn---preserve-empty-dirs)
[`--placeholder-filename=<filename>`](https://git-scm.com/docs/git-svn#git-svn---placeholder-filenameltfilenamegt)



# rebase

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--local`](https://git-scm.com/docs/git-svn#git-svn--l)   [`-l`](https://git-scm.com/docs/git-svn#git-svn--l) | not planned(*)



# dcommit

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--no-rebase`](https://git-scm.com/docs/git-svn#git-svn---no-rebase) | not planned(*)
[`--commit-url <URL>`](https://git-scm.com/docs/git-svn#git-svn---commit-urlltURLgt) | not planned(*)
[`--mergeinfo=<mergeinfo>`](https://git-scm.com/docs/git-svn#git-svn---mergeinfoltmergeinfogt) | not planned(*)
[`--interactive`](https://git-scm.com/docs/git-svn#git-svn---interactive) | not planned(*)



# branch

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--message`](https://git-scm.com/docs/git-svn#git-svn--m)                      [`-m`](https://git-scm.com/docs/git-svn#git-svn--m)
[`--tag`](https://git-scm.com/docs/git-svn#git-svn--t)                          [`-t`](https://git-scm.com/docs/git-svn#git-svn--t)
[`--destination=<path>`](https://git-scm.com/docs/git-svn#git-svn--dltpathgt)   [`-d<path>`](https://git-scm.com/docs/git-svn#git-svn--dltpathgt)
[`--username`](https://git-scm.com/docs/git-svn#git-svn---username)
[`--commit-url`](https://git-scm.com/docs/git-svn#git-svn---commit-url)
[`--parents`](https://git-scm.com/docs/git-svn#git-svn---parents)



# log

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--revision=<n>[:<n>]`](https://git-scm.com/docs/git-svn#git-svn--rltngtltngt)   [`-r <n>[:<n>]`](https://git-scm.com/docs/git-svn#git-svn--rltngtltngt)
[`--verbose`](https://git-scm.com/docs/git-svn#git-svn--v)                        [`-v`](https://git-scm.com/docs/git-svn#git-svn--v)
[`--limit=<n>`](https://git-scm.com/docs/git-svn#git-svn---limitltngt)
[`--incremental`](https://git-scm.com/docs/git-svn#git-svn---incremental)
[`--show-commit`](https://git-scm.com/docs/git-svn#git-svn---show-commit)
[`--oneline`](https://git-scm.com/docs/git-svn#git-svn---oneline)



# blame

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--git-format`](https://git-scm.com/docs/git-svn#git-svn---git-format)



# find-rev

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--before`](https://git-scm.com/docs/git-svn#git-svn--B)   [`-B`](https://git-scm.com/docs/git-svn#git-svn--B)
[`--after`](https://git-scm.com/docs/git-svn#git-svn--A)    [`-A`](https://git-scm.com/docs/git-svn#git-svn--A)



# commit-diff

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--message=<msg>`](https://git-scm.com/docs/git-svn#git-svn--mltmsggt)          [`-m <msg>`](https://git-scm.com/docs/git-svn#git-svn--mltmsggt)
[`--file=<filename>`](https://git-scm.com/docs/git-svn#git-svn--Fltfilenamegt)   [`-F <filename>`](https://git-scm.com/docs/git-svn#git-svn--Fltfilenamegt)



# reset

| Argument | Supported by GitExtensions.SVN |
| -------- | ------------------------------ |
[`--revision=<n>`](https://git-scm.com/docs/git-svn#git-svn--rltngt)   [`-r <n>`](https://git-scm.com/docs/git-svn#git-svn--rltngt)
[`--parent`](https://git-scm.com/docs/git-svn#git-svn--p)