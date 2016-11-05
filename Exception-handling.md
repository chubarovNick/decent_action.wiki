Configuration allow handle exceptions with specific handlers. Handler is `Proc` object with action parameter

```ruby
DecentAction.configure do |config|
  config.handle_exception DecentAction::Exception::InvalidError , Proc.new {|action| render json: action.contract.errors_hash, status: 422 }
end
```