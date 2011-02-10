h2. Todos

h3. before people can start using it (eg: on Fourmidable)
* javascript aspects...
** take care of some ui bugs (see commit log) (in master now)
** <del>constrain blast methods based on sequence type (requires "blast_methods_for_query_type")</del> (buggy)
** <del>constrain blast databases based on blast method (uses "database_type_for_blast_method")</del> (buggy)
** <del>hide advanced params by default</del>
* <del>restyle the form (Cedric!?!)</del>
* <del>fix sequence type guess. Do a lazy cleanup of the sequence ("bioruby/bioruby#14":https://github.com/bioruby/bioruby/issues#issue/14). And only guess if we have more than 50 remaining characters.</del>
* <del>format the results (both blast & sequence retrieval) at least a little bit (just but a box and a background) - whether they show on separate pages or new pages doesn't matter).</del>
* <del>make sure we use advanced params, and check they contains no | or ; (for security)</del>


h3. before distributing/advertising as server
* <del>remove unnecessary output thats being printed to stdout (eg: make command? silent)</del>
* add line giving exact server url (n00b-biologists don't know what "== Sinatra/1.1.0 has taken the stage on 4567 for development with backup from WEBrick" means.
* add a link to sequenceserver.com to the bottom of every page
* check ruby (1.8.7) and sinatra (1.1.0) versions. Let the user proceed with a warning...
```ruby
begin
  gem "bioruby",  ">=1.4.1"
rescue GEM::LoadError
  #error not installed
end
```

h3. optional
* <del>single page-ify</del> (needs some refinement though)
* Provide helper script or function. It should search for new fasta databases (ie find all files in db dir & if they don't have corresponding blast database), check if they could be fasta. if no, warn.if yes, guess whether nucleotide or protein, ask user for "title" and run makeblastdb on newly discovered databases. 
* gem distribution? (so that you can set it up as easily as sinatra.rb) or "normal" installation with server port, fasta databases & blast jconfig.yml file.
* make good webvertisement showing example (like sinatra.rb). With screenshots, demo site, feature list, "news", light documentation.
* use blast_formatter to create html output (seems like it may not work for locally executed blasts with 2.2.24)
* add evalue selection slider?
* add a "ping-back" to see who is using/installing the server where?  (possibly interactively ask for email address when user is running it the first time)
* if we can have an ncbi-type "blastgraphic" that visually summarizes hits and their coordinates (use bio-graphics - maybe with help from jan's student)