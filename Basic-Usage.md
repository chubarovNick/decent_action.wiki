##Basic usage
Define action class first:

```ruby
class Action < DecentAction::Base

  contract do
    attribute :title, String
    validates :title, presence: true

  end

  def perform
    title
  end

end
```

Then include in your action context module provide `#run` method:

```ruby
include DecentAction::Controller::RunAction
```
After that you allow `run` Actions in your action context:

```ruby
def return_title
  run(Action, {title: 'Title'})
end
```
