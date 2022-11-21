Welcome to the LinuxTips wiki!


`
if [ -z '$1' ]; then
 echo input words
 exit 0
fi
grep --color=auto -rwnI --exclude='tags' --exclude='cscope.out' --exclude='.depend' --exclude='*.html' --exclude-dir='*.svn' "${1}" .
`