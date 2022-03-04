https://habr.com/ru/company/otus/blog/507908/
https://sdkman.io/


Лучший способ

На мой взгляд, идеальным решением будет объединение двух open source — инструментов, которые существуют уже довольно давно, и возможно, вы знакомы, по крайней мере, с одним из них. Но что вы не знаете, так это то, что их можно использовать вместе.

* [DKMAN!](https://sdkman.io/)
* jEnv


После установки SDKMAN! наберите:

`$ sdk list java`

Найдите нужного вендора, версию и введите:

`$ sdk install java <id>`



`Usage: sdk <command> [candidate] [version]`
       `sdk offline <enable|disable>`

   `commands:`
       `install   or i    <candidate> [version] [local-path]`
       `uninstall or rm   <candidate> <version>`
       `list      or ls   [candidate]`
       `use       or u    <candidate> <version>`
       `config`
       `default   or d    <candidate> [version]`
       `home      or h    <candidate> <version>`
       `env       or e    [init|install|clear]`
       `current   or c    [candidate]`
       `upgrade   or ug   [candidate]`
       `version   or v`
       `broadcast or b`
       `help`
       `offline           [enable|disable]`
       `selfupdate        [force]`
       `update`
       `flush             [archives|tmp|broadcast|metadata|version]`

   `candidate  :  the SDK to install: groovy, scala, grails, gradle, kotlin, etc.`
                 `use list command for comprehensive list of candidates`
                 `eg: $ sdk list`
   `version    :  where optional, defaults to latest stable if not provided`
                 `eg: $ sdk install groovy`
   `local-path :  optional path to an existing local installation`
                 `eg: $ sdk install groovy 2.4.13-local /opt/groovy-2.4.13`

  