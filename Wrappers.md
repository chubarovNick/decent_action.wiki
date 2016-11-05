Action can be wrapped into Proc where you can add logic. Basic wrappers allowed into gem codebase
`DecentAction::ActionWrappers::Transaction` - allow wrap each action within transaction
`DecentAction::ActionWrappers::Validation` - invoke action contract validation and raise exception if it not pass
`DecentAction::ActionWrappers::Exception` - allow handle exception within your app

Configuration

Setup of wrappers in configuration:

```ruby
DecentAction.configure do |config|
  ...
  config.use DecentAction::ActionWrappers::Transaction
  config.use DecentAction::ActionWrappers::Validation
  ...
end
```
Action wrappers invoked in order specified in configuration. First action will be wrapped in `DecentAction::ActionWrappers::Transaction`, then in `DecentAction::ActionWrappers::Validation`.

