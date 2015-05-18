For crea te new shared collection repo follow the next steps:

Consider the next steps:

```bash
   $ cenit collection foo
```

Its create a folder with the structure:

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
            └── foo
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
        
Move to the new collection folder.

```bash
$ cd cenit-collection-foo
``` 

Create a new git and related GitHub's repository

```bash
   $ rake create_repo
```
 
Commit and push until you are happy with your changes
...
        
Generate a version

```bash
   $ rake version:write
```
    
Tag and push release to git

```bash
$ rake git:release
```
 
Shared your collection in https://rubygems.org

```bash
$ rake release
```
        
Visit README.md for more details.