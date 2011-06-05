### Why doesn’t sequence retrieval work?

Probably because you forgot the -parse_seqids argument when running makeblastdb (or they were formated using legacy formatdb. To indicate that a sequence is from a non--parse_seqids database, Blastplus 2.2.24 puts a space between the ‘>’ and the hit identifier.

### Can I change the path to sequence databases? The path to blast binaries?

Edit the config.yml.example file and rename it config.yml

### Can I change the web server port?

Specify -p 8080 on the commandline when launching.