# Sass notes

To include variables in your sass file 

`@import "variables";`
```
* { 
  background: $grey;
}
```

# Development Notes

Issue with webpack fix

RAILS_ENV=development bin/webpack

In application.yml

`TOR_IP:'54.172.67.164'`

To reference the tor proxy IP, use the following syntax to retrieve the RAILS_ENV environment variable:
`ENV[RAILS_ENV]`

Run vue webpacker in background: 

`bin/webpack-dev-server`