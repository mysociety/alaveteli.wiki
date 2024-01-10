## Enable Projects

Set `ENABLE_PROJECTS: true` in `config/general.yml`.

Migrate the database `bundle exec rake db:migrate` if you don't have the `projects` table.

Run `bundle exec rake db:seed` to ensure you have the roles necessary for projects.

## Create a Project

```ruby
user = User.find_by(email: 'annie@localhost')
project = Project.create(
  owner: user,
  title: 'My first project',
  briefing: '<p>Collaborate!</p>'
)

# Examples of how to add requests or batches
# Note that your user needs to have these already created
project.batches << user.info_request_batches.last
project.requests << user.info_requests.where(info_request_batch_id: nil).last

# Add some contributors
project.contributors << User.find_by(email: 'bob@localhost')
```

## Create a Project from an InfoRequestBatch

```rb
Project.instance_eval do
  def self.from_batch(batch, briefing: '<p>…</p>')
    project = new(
      owner: batch.user,
      title: batch.title,
      briefing: briefing
    )

    project.batches << batch

    project
  end
end

batch = InfoRequestBatch.find(BATCH_ID)
project = Project.from_batch(batch)
project.save
```

## View a project

Visit `/projects/1`.

## Create a dataset

```ruby
p = Project.find(1)

ks = Dataset::KeySet.create(resource: p)

k1 = Dataset::Key.create(key_set: ks, title: 'Is there anything of interest in this request?', format: 'text', order: 1)

k2 = Dataset::Key.create(key_set: ks, title: 'Did they attach a spreadsheet?', format: 'boolean', order: 2)

k3 = Dataset::Key.create(key_set: ks, title: 'How many things are there?', format: 'numeric', order: 3)
```

Note that `order` must be unique per `KeySet`.

## Generate an invite token

```ruby
project.update(invite_token: SecureRandom.hex(6))
```

## Print project URLs

```rb
# TODO: Use route helpers
puts "Project URL: " << "https://www.whatdotheyknow.com#{app.project_path(project)}"
puts "Invite URL:  " << "https://www.whatdotheyknow.com/p/#{project.invite_token}"
```

## Export a leaderboard

See [#7542](https://github.com/mysociety/alaveteli/issues/7542#issuecomment-1401698902).
