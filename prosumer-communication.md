# How and with whom do prosumers communicate?

**Do they make any HTTP requests? Who talks to whom?**

## Do prosumers talk to other things?

What is the context in which these prosumers will exist? What other types of entities will inhabit the same eco-system? Prosumers at the very bottom level are connected to hardware but the concept of an aggregator allows us to consider a loose collection of prosumers as a single prosumer. An aggregator would expose the prosumer API but would not have any direct influence on power in the grid. It would influence the grid via its 'sub-ordinate' prosumers. A typical example of this might be a household-level intelligence which aggregates the various equipment and user behaviour within the household and exposes it as a single prosumer to some wider network. These households could be further aggregated as nested prosumers following the topology of the electricity network. Large-scale aggregated prosumers could then be controlled in the context of local power plants so that demand local to power plants is maximised in preference to demand further afield.  

## Do prosumers talk to each other?

This would have implications for the API. Do prosumers ever request information at all? This is open for debate. A prosumer may forget what it is supposed to be doing or may be presented with unexpected options towards which it is ambivalent. In such cases it may make a request to some controlling entity for advice in a kind of "I've got some unexpected source/sink available if you want it". Equally, the communication may go the other way, prosumers are interrogated and controlled actively. This might be about proactive or reactive modes of operation on the part of the controlling entity.
