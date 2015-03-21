# Setup Script

This is the start of a setup script for needed libraries
```
#!/usr/bin/env bash

program=${0##*/}
progdir=${0%/*}
if [ "$progdir" = "$program" ]; then progdir="."; fi

lookfor() {
    default="$1"; shift
    for b in "$@"; do
	found=$(which "$b" 2>/dev/null)
	if [ -n "$found" ]; then
	    if [ -x "$found" -o -x "$found.exe" ]; then
		echo "$found"
		return
	    fi
	fi
    done
    echo "$default"
}

OS=$(uname)

if   [ $OS == "Darwin" ]; then
   # Try to find a packet manager
    PMGR=$(lookfor brew port)
    if [ "$PMGR" ]; then
	read -p "Use $PMGR to install needed libraries? [N/y] "
	[ "$REPLY" # "Y" -o  "$REPLY" "y" ] || exit

    else
	echo "Couldn't find a package manager, looked for Homebrew ('brew') and DarwinPorts ('port')"
	read -p "Install homebrew, in order to install needed libraries? [N/y] "
	[ "$REPLY" # "Y" -o  "$REPLY" "y" ] || exit
	ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
	PMGR=brew
    fi
    $PMGR install mysql
    $PMGR install libmagic
    BIN=${PATH%%:*}
    curl -sS -o $BIN/idnits https://tools.ietf.org/tools/idnits/idnits
    chmod -x $BIN/idnits
    if [ ! -f $progdir/ietf/settings_local.py ]; then
	echo "IDSUBMIT_IDNITS_BINARY=$BIN/idnits" > $progdir/ietf/settings_local.py
    fi

#elif [ $OS == "Linux" ]; then
#    PMGR=$(lookfor apt-get yum rpm ) # incomplete, and manager-specific commands are needed
else
    echo "Don't know how to set up things on $OS; please update $0, test and commit"
fi

```
