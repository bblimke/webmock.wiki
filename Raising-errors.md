Exception declared by **class**

```ruby
stub_request(:any, 'www.example.net').to_raise(StandardError)

RestClient.post('www.example.net', 'abc')    # ===> StandardError
```

or by **exception instance**

```ruby
stub_request(:any, 'www.example.net').to_raise(StandardError.new("some error"))
```

or by **string**

```ruby
stub_request(:any, 'www.example.net').to_raise("some error")
```

Raising **timeout errors**

```ruby
stub_request(:any, 'www.example.net').to_timeout

RestClient.post('www.example.net', 'abc')    # ===> RestClient::RequestTimeout
```
