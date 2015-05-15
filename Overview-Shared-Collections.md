```
% tree
.
├── cenit-collection-%collection_name%.gemspec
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
            └── %collection name%
                 └── build.rb
                 └── version.rb
                 └── connections
                 └── webhooks
                 └── connection_sets
                 └── translators
                 └── events
                 └── flows
                 └── libraries
            └── index.json
            └── %collection name%.rb
└── spec
    └── cenit
        └── collection
            └── %collection name%
                └── cenit-collection-%collection name%_spec.rb
                └── spec_helper.rb
        └── support
            └── samples

```