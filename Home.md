Welcome to the Netflow-TICK wiki!
This is a work in progress but will show from start to finish how to set up pmacct (https://github.com/pmacct/pmacct) to ingest NetFlow/sflow into influxdb. From there, the data can be parsed in many ways and utilized to make fancy graphs of varying degrees using kapacitor or Grafana. Eventually, I will also show how to create force-directed graphs and Sankey graphs to visualize the data. I will also show how to integrate BGPPlay into Grafana.

***
We will start with blank Debian buster servers(or containers). Each section will begin with installing the necessary software. Continuing, we will set up all the services to talk to one another.
