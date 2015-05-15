```
% tree
.
├── cenit-collection-<%= collection_name %>.gemspec
├── Gemfile
├── .gitignore
├── .rspec
├── README.md
├── Rakefile
├── LICENSE
└── bin
    └── console
    └── setup
└── lib
    └── cenit
        └── collection
            └── <%= collection_name %>
                 └── connections
                 └── webhooks
                 └── connection_sets
                 └── translators
                 └── events
                 └── flows
                 └── libraries
                 └── index.json
                 └── build.rb
                 └── version.rb
            └── <%= collection_name %>.rb
└── spec
    └── cenit
        └── collection
            └── <%= collection_name %>_spec.rb
        └── spec_helper.rb
    └── support
        └── samples

```