1. Create `lib/reset_counter_caches.rb` with the source:
```ruby
class ResetCounterCaches
  def self.reset_all(models = ActiveRecord::Base.descendants)
    new(models).reset
  end

  def initialize(models)
    @models = models
  end

  def reset
    models.each do |model|
      reset_counter_caches_for(model) unless model.abstract_class?
    end
  end

  private

  attr_reader :models

  def reset_counter_caches_for(model)
    counter_cache_associations(model).each do |association|
      reset_for(association)
    end
  end

  def counter_cache_associations(model)
    model.reflect_on_all_associations(:belongs_to).select do |association|
      association.options[:counter_cache]
    end
  end

  def reset_for(association)
    klass = association.klass
    column = association.counter_cache_column
    klass.find_each { |record| klass.reset_counters(record.id, column) }
  end
end
```

2. Add the [dumped_railers](https://github.com/fursich/dumped_railers) gem to the development group.
3. Reset your development database and re-seed.
4. In a Rails development console run:

```ruby
require 'reset_counter_caches'
ResetCounterCaches.reset_all

PublicBody.find_each { |pb| pb.update_count_caches }

require 'dumped_railers'
DumpedRailers.dump!(User, InfoRequest, PublicBody, base_dir: 'tmp/fixtures/')
```

5. Manually copy `*_count` columns from `tmp/fixtures/*` to the relevant fixtures in `spec/fixtures/*`

