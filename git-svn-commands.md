# Overview

| Command        | Options | Arguments | Supported by GitExtensions.SVN | Notes |
| -------------- | ----------- | ------------- | ------------------- | ----- |
| [init](https://git-scm.com/docs/git-svn#git-svn-eminitem)                     | to be done  | yes           | planned for v1.0 |
| [fetch](https://git-scm.com/docs/git-svn#git-svn-emfetchem)                   | to be done  | yes           | planned for v0.1 (without arguments) |
| [clone](https://git-scm.com/docs/git-svn#git-svn-emcloneem)                   | to be done  | yes           | planned for v1.0 |
| [rebase](https://git-scm.com/docs/git-svn#git-svn-emrebaseem)                 | to be done  | yes           | planned for v0.1 (without arguments) |
| [dcommit](https://git-scm.com/docs/git-svn#git-svn-emdcommitem)               | to be done  | yes           | planned for v0.1 (without arguments) |
| [branch](https://git-scm.com/docs/git-svn#git-svn-embranchem)                 | to be done  | yes           |   |
| [tag](https://git-scm.com/docs/git-svn#git-svn-emtagem)                       | to be done  | no            |   | This is a shorthand for `branch -t`.
| [log](https://git-scm.com/docs/git-svn#git-svn-emlogem)                       | to be done  | yes           |   |
| [blame](https://git-scm.com/docs/git-svn#git-svn-emblameem)                   | to be done  | yes           |   |
| [find-rev](https://git-scm.com/docs/git-svn#git-svn-emfind-revem)             | to be done  | yes           |   |
| [set-tree](https://git-scm.com/docs/git-svn#git-svn-emset-treeem)             | to be done  | no            |   |
| [create-ignore](https://git-scm.com/docs/git-svn#git-svn-emcreate-ignoreem)   | to be done  | no            |   |
| [show-ignore](https://git-scm.com/docs/git-svn#git-svn-emshow-ignoreem)       | to be done  | no            |   |
| [mkdirs](https://git-scm.com/docs/git-svn#git-svn-emmkdirsem)                 | to be done  | no            |   |
| [commit-diff](https://git-scm.com/docs/git-svn#git-svn-emcommit-diffem)       | to be done  | yes           |   |
| [info](https://git-scm.com/docs/git-svn#git-svn-eminfoem)                     | to be done  | no            |   |
| [proplist](https://git-scm.com/docs/git-svn#git-svn-emproplistem)             | to be done  | no            |   |
| [propget](https://git-scm.com/docs/git-svn#git-svn-empropgetem)               | to be done  | no            |   |
| [propset](https://git-scm.com/docs/git-svn#git-svn-empropsetem)               | to be done  | no            |   |
| [show-externals](https://git-scm.com/docs/git-svn#git-svn-emshow-externalsem) | to be done  | no            |   |
| [gc](https://git-scm.com/docs/git-svn#git-svn-emgcem)                         | to be done  | no            |   |
| [reset](https://git-scm.com/docs/git-svn#git-svn-emresetem)                   | to be done  | yes           |   |



# init

| Argument | Supported by GitExtensions.SVN | Notes |
| -------- | ------------------- | ----- |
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

| Argument | Supported by GitExtensions.SVN | Notes |
| -------- | ------------------- | ----- |
[`--localtime`](https://git-scm.com/docs/git-svn#git-svn---localtime)
[`--parent`](https://git-scm.com/docs/git-svn#git-svn---parent)
[`--ignore-refs=<regex>`](https://git-scm.com/docs/git-svn#git-svn---ignore-refsltregexgt)
[`--ignore-paths=<regex>`](https://git-scm.com/docs/git-svn#git-svn---ignore-pathsltregexgt)
[`--include-paths=<regex>`](https://git-scm.com/docs/git-svn#git-svn---include-pathsltregexgt)
[`--log-window-size=<n>`](https://git-scm.com/docs/git-svn#git-svn---log-window-sizeltngt)



# clone

| Argument | Supported by GitExtensions.SVN | Notes |
| -------- | ------------------- | ----- |
[`--preserve-empty-dirs`](https://git-scm.com/docs/git-svn#git-svn---preserve-empty-dirs)
[`--placeholder-filename=<filename>`](https://git-scm.com/docs/git-svn#git-svn---placeholder-filenameltfilenamegt)



# rebase

| Argument | Supported by GitExtensions.SVN | Notes |
| -------- | ------------------- | ----- |
[`--local`](https://git-scm.com/docs/git-svn#git-svn--l)   [`-l`](https://git-scm.com/docs/git-svn#git-svn--l)



# dcommit

| Argument | Supported by GitExtensions.SVN | Notes |
| -------- | ------------------- | ----- |
[`--no-rebase`](https://git-scm.com/docs/git-svn#git-svn---no-rebase)
[`--commit-url <URL>`](https://git-scm.com/docs/git-svn#git-svn---commit-urlltURLgt)
[`--mergeinfo=<mergeinfo>`](https://git-scm.com/docs/git-svn#git-svn---mergeinfoltmergeinfogt)
[`--interactive`](https://git-scm.com/docs/git-svn#git-svn---interactive)



# branch

| Argument | Supported by GitExtensions.SVN | Notes |
| -------- | ------------------- | ----- |
[`--message`](https://git-scm.com/docs/git-svn#git-svn--m)                      [`-m`](https://git-scm.com/docs/git-svn#git-svn--m)
[`--tag`](https://git-scm.com/docs/git-svn#git-svn--t)                          [`-t`](https://git-scm.com/docs/git-svn#git-svn--t)
[`--destination=<path>`](https://git-scm.com/docs/git-svn#git-svn--dltpathgt)   [`-d<path>`](https://git-scm.com/docs/git-svn#git-svn--dltpathgt)
[`--username`](https://git-scm.com/docs/git-svn#git-svn---username)
[`--commit-url`](https://git-scm.com/docs/git-svn#git-svn---commit-url)
[`--parents`](https://git-scm.com/docs/git-svn#git-svn---parents)



# log

| Argument | Supported by GitExtensions.SVN | Notes |
| -------- | ------------------- | ----- |
[`--revision=<n>[:<n>]`](https://git-scm.com/docs/git-svn#git-svn--rltngtltngt)   [`-r <n>[:<n>]`](https://git-scm.com/docs/git-svn#git-svn--rltngtltngt)
[`--verbose`](https://git-scm.com/docs/git-svn#git-svn--v)                        [`-v`](https://git-scm.com/docs/git-svn#git-svn--v)
[`--limit=<n>`](https://git-scm.com/docs/git-svn#git-svn---limitltngt)
[`--incremental`](https://git-scm.com/docs/git-svn#git-svn---incremental)
[`--show-commit`](https://git-scm.com/docs/git-svn#git-svn---show-commit)
[`--oneline`](https://git-scm.com/docs/git-svn#git-svn---oneline)



# blame

| Argument | Supported by GitExtensions.SVN | Notes |
| -------- | ------------------- | ----- |
[`--git-format`](https://git-scm.com/docs/git-svn#git-svn---git-format)



# find-rev

| Argument | Supported by GitExtensions.SVN | Notes |
| -------- | ------------------- | ----- |
[`--before`](https://git-scm.com/docs/git-svn#git-svn--B)   [`-B`](https://git-scm.com/docs/git-svn#git-svn--B)
[`--after`](https://git-scm.com/docs/git-svn#git-svn--A)    [`-A`](https://git-scm.com/docs/git-svn#git-svn--A)



# commit-diff

| Argument | Supported by GitExtensions.SVN | Notes |
| -------- | ------------------- | ----- |
[`--message=<msg>`](https://git-scm.com/docs/git-svn#git-svn--mltmsggt)          [`-m <msg>`](https://git-scm.com/docs/git-svn#git-svn--mltmsggt)
[`--file=<filename>`](https://git-scm.com/docs/git-svn#git-svn--Fltfilenamegt)   [`-F <filename>`](https://git-scm.com/docs/git-svn#git-svn--Fltfilenamegt)



# reset

| Argument | Supported by GitExtensions.SVN | Notes |
| -------- | ------------------- | ----- |
[`--revision=<n>`](https://git-scm.com/docs/git-svn#git-svn--rltngt)   [`-r <n>`](https://git-scm.com/docs/git-svn#git-svn--rltngt)
[`--parent`](https://git-scm.com/docs/git-svn#git-svn--p)