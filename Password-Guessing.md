# CEWL

    cewl -d 2 -m 5 -w [file name] [site]

- _-d_: scan depth
- _-m_: minimum word length
- _-w_: output file

# RSMangler

    rsmangler -m # -x # -t -f [file name] -o [file name]

- _-m_: minimum word length
- _-x_: maximum word length
- _-t_: l33t-ify words
- _-f_: input file (list of passwords to mangle)
- _-o_: output file (list of mangled passwords)

# Medusa

    medusa -h [host] -u [username] -P [file name] -f -M http

- _-h_: host
- _-u_: test username
- _-p_: test password
- _-P_: file containing test passwords
- _-f_: stop scanning after correct user/pass
- _-M_: name of module to execute

# NCrack

    ncrack --user [username] [host] -P [file name] -v

- _--user_: username
- _-U_: username file
- _--pass_: password
- _-P_: password list
- _-v_: verbose

