# Ruby code style seguido pela Pródiga

#### Use 2 espaços para identação, nunca tabs.
#### Use espaços em torno de operadores, pontos, vírgulas, ponto e vírgula e em torno de {}.

```ruby
sum = 1 + 2
a, b = 1, 2
[1, 2, 3].each { |e| puts e }
class FooError < StandardError; end
```

#### Não coloque espaços em torno de (, [ and antes de ) ou ].

```ruby
values = [1, 2, 3]
filter(values)
```

#### Não adicione linha em branco após uma definição de classe, método, spec ou seus respectivos end.

```ruby
  # Ao invés disso...
  class MyClass

    def my_method

      # ...

    end

  end

  # ...Você deve fazer isso
  class MyClass
    def my_method
      # ...
    end
  end
```

#### Alinhe parametros de chamadas de métodos se seu alcance ultrapassar uma linha.

  ```ruby
    # ruim (linha muito longa)
    def send_mail(source)
      Mailer.deliver(to: 'bob@example.com', from: 'us@example.com', subject: 'Important message', body: source.text)
    end

    # ruim (dupla identação)
    def send_mail(source)
      Mailer.deliver(
          to: 'bob@example.com',
          from: 'us@example.com',
          subject: 'Important message',
          body: source.text)
    end

    # bom
    def send_mail(source)
      Mailer.deliver(to: 'bob@example.com',
                     from: 'us@example.com',
                     subject: 'Important message',
                     body: source.text)
    end

    # muito boa (identação normal)
    def send_mail(source)
      Mailer.deliver(
        to: 'bob@example.com',
        from: 'us@example.com',
        subject: 'Important message',
        body: source.text
      )
    end
  ```

#### Indente métodos privados na mesma coluna de métodos públicos. Deixe métodos privados no final da classe ou módulo.

```ruby
  class SomeClass
    def find(name)
      # ...
    end

    private

    def update_cached_values
      # ...
    end
  end
```

#### Não use unless com else. Ao invés disso, use if.

```ruby
  # Ao invés disso...
  unless success?
    puts 'failure'
  else
    puts 'success'
  end

  # ...Use isto.
  if success?
    puts 'success'
  else
    puts 'failure'
  end
```

#### Não use for, a menos que tenha um bom motivo. User each.

#### Evite usar return quando não obrigatório.

```ruby
  # Ao invés disso...
  def filter(values)
    return values.select { |value| value.allowed? }
  end

  # ...use isto.
  def filter(values)
    values.select { |value| value.allowed? }
  end
```

#### Evite self quando não for necessário

```ruby
  # Ao invés disso...
  def big_name
    self.name * 50
  end

  # ...use isto.
  def big_name
    name * 50
  end
```

#### Use attr_* para definir métodos triviais

```ruby
  # Ao invés disso...
  class Person
    def initialize(name, age)
      @name = name
      @age = age
    end

    def name
      @name
    end

    def age
      @age
    end
  end

  # ...você deve usar isto.
  class Person
    attr_reader :name, :age

    def initialize(name, age)
      @name = name
      @age = age
    end
  end
```
