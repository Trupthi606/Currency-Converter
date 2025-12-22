2025-12-22 22:48:39.314 [info] [main] Log level: Info
2025-12-22 22:48:39.314 [info] [main] Validating found git in: "C:\Program Files\Git\cmd\git.exe"
2025-12-22 22:48:39.314 [info] [main] Using git "2.52.0.windows.1" from "C:\Program Files\Git\cmd\git.exe"
2025-12-22 22:48:39.314 [info] [Model][doInitialScan] Initial repository scan started
2025-12-22 22:48:39.343 [info] > git rev-parse --show-toplevel [84ms]
2025-12-22 22:48:39.582 [info] > git rev-parse --git-dir --git-common-dir --show-superproject-working-tree [219ms]
2025-12-22 22:48:39.656 [info] [Model][openRepository] Opened repository (path): c:\Users\TANISHA\OneDrive\Desktop
2025-12-22 22:48:39.657 [info] [Model][openRepository] Opened repository (real path): c:\Users\TANISHA\OneDrive\Desktop
2025-12-22 22:48:39.657 [info] [Model][openRepository] Opened repository (kind): repository
2025-12-22 22:48:39.965 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [240ms]
2025-12-22 22:48:39.965 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:48:39.965 [info] > git rev-parse --show-toplevel [266ms]
2025-12-22 22:48:39.967 [info] [Model][doInitialScan] Initial repository scan completed - repositories (1), closed repositories (0), parent repositories (0), unsafe repositories (0)
2025-12-22 22:48:39.968 [info] > git config --get commit.template [280ms]
2025-12-22 22:48:40.399 [info] > git status -z -uall [420ms]
2025-12-22 22:48:40.403 [info] > git rev-parse --show-toplevel [378ms]
2025-12-22 22:48:40.404 [info] > git log --format=%H%n%aN%n%aE%n%at%n%ct%n%P%n%D%n%B -z -n51 --shortstat --follow -- c:\Users\TANISHA\OneDrive\Desktop\currency converter\frontend [397ms]
2025-12-22 22:48:40.405 [info] fatal: your current branch 'master' does not have any commits yet
2025-12-22 22:48:40.434 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [443ms]
2025-12-22 22:48:40.513 [info] > git show --textconv :currency converter/frontend [180ms]
2025-12-22 22:48:40.513 [info] > git ls-files --stage -- currency converter/frontend [167ms]
2025-12-22 22:48:40.565 [info] > git check-ignore -v -z --stdin [252ms]
2025-12-22 22:48:40.582 [info] > git hash-object -t tree /dev/null [149ms]
2025-12-22 22:48:40.589 [info] > git rev-parse --show-toplevel [92ms]
2025-12-22 22:48:40.589 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [118ms]
2025-12-22 22:48:40.589 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:48:40.590 [error] [GitHistoryProvider][resolveHEADMergeBase] Failed to resolve merge base for master: Error: No such branch: master.
2025-12-22 22:48:40.648 [info] > git hash-object -t tree /dev/null [99ms]
2025-12-22 22:48:40.648 [warning] [GitFileSystemProvider][readFile] File not found - git:/c%3A/Users/TANISHA/OneDrive/Desktop/currency%20converter/frontend.git?%7B%22path%22%3A%22c%3A%5C%5CUsers%5C%5CTANISHA%5C%5COneDrive%5C%5CDesktop%5C%5Ccurrency%20converter%5C%5Cfrontend%22%2C%22ref%22%3A%22%22%7D
2025-12-22 22:48:40.648 [info] > git hash-object -t tree /dev/null [115ms]
2025-12-22 22:48:40.648 [warning] [GitFileSystemProvider][stat] File not found - git:/c%3A/Users/TANISHA/OneDrive/Desktop/currency%20converter/frontend.git?%7B%22path%22%3A%22c%3A%5C%5CUsers%5C%5CTANISHA%5C%5COneDrive%5C%5CDesktop%5C%5Ccurrency%20converter%5C%5Cfrontend%22%2C%22ref%22%3A%22%22%7D
2025-12-22 22:48:40.649 [info] > git config --get commit.template [141ms]
2025-12-22 22:48:40.732 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [129ms]
2025-12-22 22:48:40.732 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:48:40.845 [info] > git status -z -uall [99ms]
2025-12-22 22:48:40.850 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [91ms]
2025-12-22 22:48:40.875 [info] > git fetch [1220ms]
2025-12-22 22:48:40.972 [info] > git config --get commit.template [98ms]
2025-12-22 22:48:40.976 [info] > git config --get commit.template [86ms]
2025-12-22 22:48:40.995 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [82ms]
2025-12-22 22:48:40.995 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:48:41.014 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [83ms]
2025-12-22 22:48:41.014 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:48:41.117 [info] > git status -z -uall [92ms]
2025-12-22 22:48:41.134 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [96ms]
2025-12-22 22:48:41.767 [info] > git log --format=%H%n%aN%n%aE%n%at%n%ct%n%P%n%D%n%B -z -n51 --shortstat --follow -- c:\Users\TANISHA\OneDrive\Desktop\currency converter\frontend [75ms]
2025-12-22 22:48:41.767 [info] fatal: your current branch 'master' does not have any commits yet
2025-12-22 22:48:42.922 [info] > git log --format=%H%n%aN%n%aE%n%at%n%ct%n%P%n%D%n%B -z -n51 --shortstat --follow -- c:\Users\TANISHA\OneDrive\Desktop\currency converter\frontend [115ms]
2025-12-22 22:48:42.922 [info] fatal: your current branch 'master' does not have any commits yet
2025-12-22 22:48:45.039 [info] > git config --get commit.template [98ms]
2025-12-22 22:48:45.054 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [92ms]
2025-12-22 22:48:45.054 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:48:45.154 [info] > git status -z -uall [86ms]
2025-12-22 22:48:45.164 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [85ms]
2025-12-22 22:48:50.266 [info] > git config --get commit.template [84ms]
2025-12-22 22:48:50.279 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [83ms]
2025-12-22 22:48:50.279 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:48:50.369 [info] > git status -z -uall [77ms]
2025-12-22 22:48:50.381 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [74ms]
2025-12-22 22:49:02.581 [info] > git check-ignore -v -z --stdin [111ms]
2025-12-22 22:49:25.101 [info] > git config --get commit.template [88ms]
2025-12-22 22:49:25.128 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [92ms]
2025-12-22 22:49:25.128 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:49:25.245 [info] > git status -z -uall [101ms]
2025-12-22 22:49:25.248 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [83ms]
2025-12-22 22:49:31.211 [info] > git config --get commit.template [80ms]
2025-12-22 22:49:31.227 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [78ms]
2025-12-22 22:49:31.227 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:49:38.458 [info] [main] Log level: Info
2025-12-22 22:49:38.458 [info] [main] Validating found git in: "C:\Program Files\Git\cmd\git.exe"
2025-12-22 22:49:38.458 [info] [main] Using git "2.52.0.windows.1" from "C:\Program Files\Git\cmd\git.exe"
2025-12-22 22:49:38.459 [info] [Model][doInitialScan] Initial repository scan started
2025-12-22 22:49:38.514 [info] > git rev-parse --show-toplevel [78ms]
2025-12-22 22:49:39.093 [info] > git rev-parse --git-dir --git-common-dir --show-superproject-working-tree [345ms]
2025-12-22 22:49:39.115 [info] [Model][openRepository] Opened repository (path): c:\Users\TANISHA\OneDrive\Desktop
2025-12-22 22:49:39.115 [info] [Model][openRepository] Opened repository (real path): c:\Users\TANISHA\OneDrive\Desktop
2025-12-22 22:49:39.115 [info] [Model][openRepository] Opened repository (kind): repository
2025-12-22 22:49:39.118 [info] [Model][doInitialScan] Initial repository scan completed - repositories (1), closed repositories (0), parent repositories (0), unsafe repositories (0)
2025-12-22 22:49:39.326 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [107ms]
2025-12-22 22:49:39.326 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:49:39.327 [info] > git rev-parse --show-toplevel [151ms]
2025-12-22 22:49:39.327 [info] > git config --get commit.template [166ms]
2025-12-22 22:49:39.424 [info] > git status -z -uall [85ms]
2025-12-22 22:49:39.436 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [83ms]
2025-12-22 22:49:39.571 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [106ms]
2025-12-22 22:49:39.571 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:49:39.571 [error] [GitHistoryProvider][resolveHEADMergeBase] Failed to resolve merge base for master: Error: No such branch: master.
2025-12-22 22:49:39.584 [info] > git config --get commit.template [100ms]
2025-12-22 22:49:39.609 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [103ms]
2025-12-22 22:49:39.609 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:49:39.699 [info] > git status -z -uall [79ms]
2025-12-22 22:49:39.709 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [77ms]
2025-12-22 22:49:39.819 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [78ms]
2025-12-22 22:49:39.819 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:49:39.819 [info] > git config --get commit.template [93ms]
2025-12-22 22:49:39.902 [info] > git status -z -uall [72ms]
2025-12-22 22:49:39.922 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [77ms]
2025-12-22 22:49:40.399 [info] > git fetch [1284ms]
2025-12-22 22:49:40.547 [info] > git config --get commit.template [132ms]
2025-12-22 22:49:40.553 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [124ms]
2025-12-22 22:49:40.553 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:49:40.653 [info] > git status -z -uall [84ms]
2025-12-22 22:49:40.662 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [79ms]
2025-12-22 22:49:42.970 [info] > git config --get commit.template [102ms]
2025-12-22 22:49:42.982 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [85ms]
2025-12-22 22:49:42.982 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:49:43.077 [info] > git status -z -uall [83ms]
2025-12-22 22:49:43.092 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [86ms]
2025-12-22 22:49:49.318 [info] > git show --textconv :currency conveter java/java [98ms]
2025-12-22 22:49:49.330 [info] > git ls-files --stage -- currency conveter java/java [95ms]
2025-12-22 22:49:49.400 [info] > git hash-object -t tree /dev/null [70ms]
2025-12-22 22:49:49.400 [warning] [GitFileSystemProvider][readFile] File not found - git:/c%3A/Users/TANISHA/OneDrive/Desktop/currency%20conveter%20java/java.git?%7B%22path%22%3A%22c%3A%5C%5CUsers%5C%5CTANISHA%5C%5COneDrive%5C%5CDesktop%5C%5Ccurrency%20conveter%20java%5C%5Cjava%22%2C%22ref%22%3A%22%22%7D
2025-12-22 22:49:49.410 [info] > git hash-object -t tree /dev/null [68ms]
2025-12-22 22:49:49.410 [warning] [GitFileSystemProvider][stat] File not found - git:/c%3A/Users/TANISHA/OneDrive/Desktop/currency%20conveter%20java/java.git?%7B%22path%22%3A%22c%3A%5C%5CUsers%5C%5CTANISHA%5C%5COneDrive%5C%5CDesktop%5C%5Ccurrency%20conveter%20java%5C%5Cjava%22%2C%22ref%22%3A%22%22%7D
2025-12-22 22:49:49.582 [info] > git check-ignore -v -z --stdin [78ms]
2025-12-22 22:49:50.238 [info] > git config --get commit.template [98ms]
2025-12-22 22:49:50.269 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [97ms]
2025-12-22 22:49:50.269 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:49:50.370 [info] > git status -z -uall [89ms]
2025-12-22 22:49:50.380 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [86ms]
2025-12-22 22:50:05.173 [info] > git log --format=%H%n%aN%n%aE%n%at%n%ct%n%P%n%D%n%B -z --shortstat --diff-merges=first-parent -n50 --skip=0 --topo-order --decorate=full --stdin [73ms]
2025-12-22 22:50:05.173 [info] fatal: bad revision 'refs/heads/master'
2025-12-22 22:50:05.174 [error] [GitHistoryProvider][provideHistoryItems] Failed to get history items with options '{"historyItemRefs":["refs/heads/master"],"limit":50,"skip":0}': Failed to execute git {
  "exitCode": 128,
  "gitCommand": "log",
  "stdout": "",
  "stderr": "fatal: bad revision 'refs/heads/master'\n"
}
2025-12-22 22:50:05.802 [info] > git check-ignore -v -z --stdin [97ms]
2025-12-22 22:50:15.931 [info] > git push [84ms]
2025-12-22 22:50:15.931 [info] fatal: The current branch master has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream trupthi master

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.
2025-12-22 22:50:16.034 [info] > git config --get commit.template [87ms]
2025-12-22 22:50:16.036 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [73ms]
2025-12-22 22:50:16.036 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:50:16.128 [info] > git status -z -uall [80ms]
2025-12-22 22:50:16.138 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [74ms]
2025-12-22 22:50:16.391 [info] > git push -u trupthi master [235ms]
2025-12-22 22:50:16.391 [info] error: src refspec master does not match any
error: failed to push some refs to 'https://github.com/Trupthi606/Currency-Converter.git'
2025-12-22 22:50:16.510 [info] > git config --get commit.template [97ms]
2025-12-22 22:50:16.519 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [87ms]
2025-12-22 22:50:16.519 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:50:16.613 [info] > git status -z -uall [81ms]
2025-12-22 22:50:16.633 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [82ms]
2025-12-22 22:50:55.147 [info] > git -c user.useConfigOnly=true commit --quiet [97ms]
2025-12-22 22:50:55.148 [info] Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: no email was given and auto-detection is disabled
2025-12-22 22:50:55.265 [info] > git config --get-all user.name [89ms]
2025-12-22 22:50:55.382 [info] > git config --get commit.template [98ms]
2025-12-22 22:50:55.394 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [91ms]
2025-12-22 22:50:55.394 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:50:55.495 [info] > git status -z -uall [87ms]
2025-12-22 22:50:55.518 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [88ms]
2025-12-22 22:50:59.113 [info] > git config --get commit.template [98ms]
2025-12-22 22:50:59.131 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [91ms]
2025-12-22 22:50:59.132 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:50:59.233 [info] > git status -z -uall [84ms]
2025-12-22 22:50:59.245 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [79ms]
2025-12-22 22:51:13.592 [info] > git -c user.useConfigOnly=true commit --quiet [134ms]
2025-12-22 22:51:13.592 [info] Author identity unknown

*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: no email was given and auto-detection is disabled
2025-12-22 22:51:13.693 [info] > git config --get-all user.name [81ms]
2025-12-22 22:51:13.806 [info] > git config --get commit.template [94ms]
2025-12-22 22:51:13.822 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [87ms]
2025-12-22 22:51:13.822 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:51:13.925 [info] > git status -z -uall [85ms]
2025-12-22 22:51:13.934 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [75ms]
2025-12-22 22:51:17.291 [info] > git config --get commit.template [117ms]
2025-12-22 22:51:17.304 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [112ms]
2025-12-22 22:51:17.304 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:51:17.413 [info] > git status -z -uall [94ms]
2025-12-22 22:51:17.429 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [92ms]
2025-12-22 22:51:25.541 [info] > git config --get commit.template [102ms]
2025-12-22 22:51:25.543 [info] > git for-each-ref --format=%(refname)%00%(upstream:short)%00%(objectname)%00%(upstream:track)%00%(upstream:remotename)%00%(upstream:remoteref) --ignore-case refs/heads/master refs/remotes/master [84ms]
2025-12-22 22:51:25.543 [warning] [Git][getBranch] No such branch: master
2025-12-22 22:51:25.652 [info] > git status -z -uall [93ms]
2025-12-22 22:51:25.663 [info] > git for-each-ref --sort -committerdate --format %(refname)%00%(objectname)%00%(*objectname) [90ms]

