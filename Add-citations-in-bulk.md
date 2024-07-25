
```ruby
me = User.find(USER_ID)
uri = 'https://example.com'
ctype = 'journalism academic campaigning other' # pick one

# info_requests = InfoRequest.where…

info_requests.each { |ir| ir.citations.create!(user: me, source_url: uri, type: ctype) }
```