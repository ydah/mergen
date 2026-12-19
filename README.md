<h1 align="center">
  <a href="https://ydah.github.io/mergen/"><img src="docs/gem.svg" width="80" alt=""></a><br>
  mergen
</h1>

<p align="center">
  <a href="https://rubygems.org/gems/mergen"><img src="https://img.shields.io/gem/v/mergen?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="mergen.gemspec"><img src="https://img.shields.io/badge/Ruby-3.1%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.1.0"></a>
  <a href="https://github.com/ydah/mergen/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/mergen/main.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
</p>

<p align="center">
  <a href="https://ydah.github.io/mergen/">Website</a> · <a href="#installation">Installation</a> · <a href="#usage">Usage</a>
</p>

A tool to create mermaid class diagrams from Ruby code.

## Installation

```bash
$ gem install mergen
```

## Usage

### From Command Line

```bash
$ mergen path/to/ruby/files -o diagram.md
```

### From Ruby Code

```ruby
require 'mergen'

generator = Mergen::Generator.new('path/to/ruby/files')
diagram = generator.generate

# Display the output
puts diagram

# Or save to a file
File.write('diagram.md', diagram)
```

## Output Example

The generated class diagram in Mermaid syntax will look like this:

```
classDiagram
  class Person {
    + name : property
    + age : property
    + initialize(name, age)
    + greet()
  }
  
  class Employee {
    + department : property
    + position : property
    + work()
  }
  
  Person <|-- Employee
```

## License

Distributed under the [MIT License](LICENSE.txt).
