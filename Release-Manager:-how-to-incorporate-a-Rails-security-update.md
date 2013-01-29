The 2-3-stable branch of Rails will currently be updated with critical security fixes [1]. In order to have some flexibility to apply patches for security issues that are not considered critical, we maintain our own clone of the rails repo [2], and the Gemfile in Alaveteli pull rails from that. To update to a newer version of Rails that has been tagged in the main rails repository [3], create a local clone of the mysociety rails repository, add the main repo as a remote, and fetch from there. Don't update the 2-3-stable branch of the mysociety repository - Alaveteli release 6.9.1.1 points at this and we don't want people to get a newer version of Rails without the corresponding changes to `Gemfile`, `Gemfile.lock` and `config/environment.rb`. If you need to merge in patches not in the main repo, you can use the staging branch [4]. Tag the commit there you want to upgrade to (or if you just want to upgrade to a tag in the main repo, note which one), and add it to the Alaveteli Gemfile. 


[1] https://groups.google.com/forum/?hl=en&fromgroups=#!topic/rubyonrails-security/G4TTUDDYbNA

[2] https://github.com/mysociety/rails

[3] https://github.com/rails/rails

[4] https://github.com/mysociety/rails/tree/staging