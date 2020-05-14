# Prerequisites

Before to think about running Kadok in your environment, you must create an application
on Discord's developer portal: https://discord.com/developers/applications

For Discord documentation on how to create an application and add it to your Guild see: https://discord.com/developers/docs/intro

# Installation

To install the bot locally you can run:

~~~ sh
  go install github.com/Terag/kadok
~~~

# Run

## Simple

You can run it by calling it from your shell:

~~~ shell script
kadok.exe -t <bot-token> (-p <properties-file>)
~~~

Available options:

 - -t \<bot-token\> : **required**, bot's token to access discord's api
 - -p \<properties-file\> : optionnal, bot's properties file, by default "./properties.yaml"

## Using Docker

> Soon to come !