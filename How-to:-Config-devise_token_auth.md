It'll be a long time for those who first setup `devise_token_auth` and might be a confusing for the other who used to set `devise_token_auth` on **Rails 4**, but could not get it work as fast as expected on **Rails 5**.

First, you need to add `gem 'devise_token_auth', 'desired version'` to your Gemfile and run `bundle install`.

And, this is the [link](https://github.com/PirunSeng/hrms/commit/df97ac0628a8dc57b8f03d21826bd64c7f692472) to how you would set `devise_token_auth` for your **Rails 5** app.

There is a sample Department resource with an authentication test coverage.