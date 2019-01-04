## Having trouble importing components despite paths being correct?

Running `react-native start --reset-cache` solved this problem for me

## NPM install issue.  Something about package-lock.json

Running node version 10.14.2 and deleting package-lock.json solve it for me.
Run `rm package-lock.json` to remove package-lock.json