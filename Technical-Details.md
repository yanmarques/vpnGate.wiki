# How it works
After reading above topics about the _why to_ we come to the _how to_. As stated in this project description, it covers a free VPN service able to maintain itself. Now let's dig in about how I get to implement this, actually how I would implement it because I do not finished it, but the idea was already built. 

## Free? Auto maintain?
I agree with everything takes a cost, and to keep these service free, it cost too. The mainly costs would be from the VPN server itself, because would need a VPS running the VPN software and also a public IP. The other big cost would be the web server where people would access in order to get the credentials to the VPN. I as maintainer would keep the VPN server on with donations and my own resources. The auto maintain part is about the web server, where would be developed a way to people around the world to help me and help others to access the web server. 

These implementation is where the magic begins, I would say. The next topics will be presented in detail how all this would be possible. But some introduction is advised. In the time I started to write this tool I was learning to play with blockchains, and what it is used for and how it works. Spoiler: all implementation details are done using blockchains to democratise and in a certain way distribute data. Let's talk a little about blockchains (one should look elsewhere for more details).

**What are blockchain?**

A data structure which holds data with a signature of this data and a value that proves you can create the assigned data. This value is usually called `proof of work` (POW), and generally it is a number very hard to find, computationally speaking, but easily to verify it's correctness. It means that every time you want to submit some `block` of data, one have to prove that spent some time looking for a proof of work. And how does this tool benefits from this? Well, the tool would use the very basic concept of proof of work, where each new user who wanted access to the VPN service, would have to spent some time calcultating the proof of work. This is not the perfect solution, based that powerfull computers would find POW faster than slower ones.

A blockchain alone is just a piece of static democratized data. It needs to be accessed externally from other parties to exchange information. That part is addressed in the next topic.

### Blockchain API
The machine needs to gather information from other machines, and send its own information to other machines. But what machines to exchange information to? When to send information to other machines? Should we trust information from other machines? 

Well these are hard questions to answer, and generally the main ones. That being said, let's take this step by step.

**What are the machines we should exchange information?**

Like every other peer-to-peer software, yes we are talking about P2P applications, we need an initial environment. The first machine has the function to help others (and itself) to initiate the distributed network. This mentioned process is usually called bootstrapping.

**Should we trust information from other machines?**

The tool would do the following: check then trust. The blockchain will first try to validate every block in the chain, and it can do that by checking the proof of work and the hash calculated from the lastest blocks. When the blockchain was verified there is no other option but to trust this new blockchain. Certainly every machine should only accept blockchains from known parties.

**When to send information to other machines?**

Another protocols of P2P communication distribution, like gossip protocol, do exchange info with high frequency. However it can be changed according to application needs. For this tool, we must ensure that every machine gets the latest contents. Why? This is because the blockchain could get inconsistent. Let us take an example:

Two machines are running the user's mail blockchain, and both are known to each other, so they can exchange their blockchains. There are huge latency in the network, that means the time to do exchanges are large. Then some client register himself into the first machine, later on the blockchain of the first machine is changed. In the meanwhile, another client register himself into the second machine, and the blockchain of the second machine is changed. Now we have two blockchains different in the timeline. Assuming this happened very quickly, now the machines received updated information from each other, both verified the blockchain is valid, but the size of the received blockchain equals its own blockchain, and they stupidly assume there is nothing to update, so both became inconsistent. 

The above situation is very hard to solve and also very hard to happen but not impossible. One way to handle this, is to choose  one blockchain as correct, and discard the other, meaning that one of the clients would be forgotten. It shows that when anything is changed, every other machine should be notified about it. 

As we can also notice, there is one special place to occur incosistencies, the register action. At the register action, could be implemented a method to force some exchange with others, then register the user, and later notifying others about what just changed. It means a long wait for the user when registering, but I guess this is not a big deal, although it could be masked with some javascript code and fancy stuff on the client side.

#### Consensus
Consensus is an algorithm used to exchange chains with others using a blockchain. There exists many consensus algorithms, but this tool requires a custom one. As explained earlier, we must ensure everyone gets the latest content. So whenever something changes, everyone in the network should be notified. We get now into a question, how to contact every node in the network, with the lowest effort. The network we are looking for is a distributed network, with a peer-to-peer connection, however every node can reach every other node in the network by a neighbour.

Not much didatic content there exists in the web, but with my graph college studies, I could mix some principles until getting what I was looking for. I am going to show a graph architecture, with the corresponding properties:
  - undirected, vertices flow in and out
  - every subgraph is a complete graph
  - every subgraph may or may not be connected with another subgraph, also called children

![Example of a complete graph](https://upload.wikimedia.org/wikipedia/commons/b/be/3-simplex_graph.svg)

The big deal here, is to structure the graph in a correct manner. I mean, when the structure is build, or even rebuild, we must ensure every layer of nodes, do not exceed some threshold, and that would keep the structure balanced.

To spread information across the nodes, requires at most `2 + N` requests, where N is the threshold of nodes per layer and 2 is because the node will try to contact a parent and one random child. Let us make step by step.
  - the source node decides to spread information, so it would ask his parent node, a random child, and it's siblings, wheter all they exists, to spread the updated information.
  - the parent would (maybe) receive a request to spread information from a child, and because the source was a registered child, it would perform the same operation as the source node just did, however would not send to any child.
  - a random child would (maybe) receive a request to spread information from a parent, and because the source was a registered parent, it would perform the same operation as the source node just did, however would not send to the parent.
  - the sibling node would receive a request to spread information from a sibling, and because the source was a registered sibling, it would only send to a random child, wheter it exists.

Look at this gif:

![Gif representing a spread with an random network](https://github.com/yanmarques/vpnGate/raw/master/k-spread.gif)