## Vagrantfile

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/xenial32"
  config.vm.provision "shell", inline: <<-SHELL
    apt install ruby ruby-dev 
    gem install bundler rake
  SHELL
end
```

## create and sign into box

```console
vagrant up
vagrant ssh
```

## run tests

```console
rake
```

## 🎉 
