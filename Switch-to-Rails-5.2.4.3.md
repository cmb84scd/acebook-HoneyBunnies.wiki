Do the following steps:

git fetch origin profile-picture

git branch --set-upstream-to=origin/profile-picture

git pull

Delete Gemfile.lock

bundle install

rails -v # to confirm 

rails active_storage:install

rails db:migrate

gem install activestorage-validator # [Link](https://github.com/aki77/activestorage-validator)

rspec # to confirm all in order!!!