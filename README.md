<div align="center">

# Mergen

<p align="center">
  <a href="https://rubygems.org/gems/mergen"><img src="https://img.shields.io/gem/v/mergen?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/mergen"><img src="https://img.shields.io/gem/dt/mergen?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="mergen.gemspec"><img src="https://img.shields.io/badge/Ruby-3.1%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.1.0"></a>
  <a href="https://github.com/ydah/mergen/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/mergen/main.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/mergen/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/mergen/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://github.com/ydah/mergen/actions/workflows/zizmor.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/mergen/zizmor.yml?style=flat-square&amp;branch=main&amp;label=zizmor" alt="zizmor status"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/mergen/issues"><img src="https://img.shields.io/github/issues/ydah/mergen?style=flat-square&amp;label=issues" alt="Open issues"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> · <a href="#usage">Usage</a> · <a href="#license">License</a>
</p>

</div>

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
