We can use:

*http protocol:

wget or curl:
Lors du telechargement sur un site miroir, il faut verifier le md5sum pour s'assurer que la version est bonne et non corrompu, ou non infecte.

> md5sum file-to-check

> md5sum -c md5sums-file

Archive:



`   # Modern GNU tar options. This works for files compressed`
   `# with gzip and bzip too`
   `tar --extract --file filename`

   `# Same as above`
   `tar -xf filename`

   `# Same as above. Leading "-" is optional`
   `tar xf filename`

   `# explicitly decompress gzip2-compressed file then`
   `# pass uncompressed result directly into tar`
   `gzip -cd filename.tgz | tar xf -`

   `# same as above, but for bzip2-compressed files`
   `bunzip2 -cd filename.tar.bz2 | tar xf -`