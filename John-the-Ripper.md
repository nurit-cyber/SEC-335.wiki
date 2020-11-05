# Crack Modes

Single-Crack: fast variations of username and other strings from passwd file

Wordlist-Crack: Uses default john password dictionary

Incremental: Brute-force – will typically run until stopped by user

# Command

    sudo unshadow /etc/passwd /etc/shadow > [file].txt
    sudo john [file].txt