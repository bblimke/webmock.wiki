Disabling and enabling WebMock 
```ruby
# Enable WebMock (all adapters)
WebMock.enable!

# Disable WebMock (all adapters)
WebMock.disable!
```

or only some http client adapters
```ruby
# Enable WebMock for all libs except Patron
WebMock.enable!(except: [:patron])

# Disable WebMock for all libs except Net::HTTP
WebMock.disable!(except: [:net_http])
```