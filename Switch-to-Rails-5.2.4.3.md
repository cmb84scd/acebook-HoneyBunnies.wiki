Do the following steps:

ensure you are on master branch

git pull

Delete Gemfile.lock

bundle install

rails -v # to confirm 

rails active_storage:install

rails db:migrate

gem install activestorage-validator # [Link](https://github.com/aki77/activestorage-validator)

rspec # to confirm all in order!!!