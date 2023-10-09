## Analyzing_Decentralized_Protocol

### 1.Download the BitTorrent software from the given link https://www.bittorrent.com/. 

![image](https://github.com/giridharan-6701/Analyzing_Decentralized_Protocol/assets/94190302/4317fcb6-5b8b-4733-88c4-ccc4093d25f3)

### 2.Then download any one Torrent file and then save it onyour device. 
![image](https://github.com/giridharan-6701/Analyzing_Decentralized_Protocol/assets/94190302/2aff6c9e-0df7-4ebe-b315-0dd31a50d5ea)

### 3.Open Wireshark in the background by choosing the appropriate interface.

![image](https://github.com/giridharan-6701/Analyzing_Decentralized_Protocol/assets/94190302/fe038953-991a-4772-9137-36815b0c0c36)

### 4.Then open your torrent file and start the download at least 20%. Stop the capture and document the answers to the**** following questions:

**Give a detailed study about the working of BitTorrent in your downloading scenario.**

1. Loading a torrent file into the BitTorrent client, a computer joins a BitTorrent network.
2. A tracker specified in the torrent file is contacted by the BitTorrent network, which contains a special server keeping track of all connected computers.
3. The bits of files in the torrent are then downloaded by the BitTorrent client.
4. That data is then uploaded to other BitTorrents by the BitTorrent clients.
5. This process creates a huge swarm of BitTorrents, all downloading and uploading the same torrent.

**Protocol Level Analysis**

_The BitTorrent peer-to-peer protocol is a communication method used by BitTorrent clients to efficiently distribute and share files among a large number of peers. It operates on a decentralized network, where each participating peer can simultaneously act as both a downloader and an uploader._

**Tracker’s status.**

![image](https://github.com/giridharan-6701/Analyzing_Decentralized_Protocol/assets/94190302/8294bd4e-9b12-483a-b604-dbb85ee02676)

_The purpose of the tracker status and trackers column in BitTorrent is to provide real-time information about the availability and connectivity of peers in the network, allowing users to track and manage the progress of their downloads and uploads._

**DHT status**

![image](https://github.com/giridharan-6701/Analyzing_Decentralized_Protocol/assets/94190302/3cdaae39-f010-4076-86aa-8d6cff841773)

_The DHT (Distributed Hash Table) status in BitTorrent refers to the functionality that allows peers to connect and discover other peers directly without relying on a central tracker, enhancing decentralization and improving the overall efficiency of the peer-to-peer network._

**Identify other peers involved in the communication**

![image](https://github.com/giridharan-6701/Analyzing_Decentralized_Protocol/assets/94190302/b9bb1f54-9e04-4db2-8cb8-7487f49650ee)

_Other Peers can be found from the Peers Column_

**Try to identify the name of the file downloaded.**

![image](https://github.com/giridharan-6701/Analyzing_Decentralized_Protocol/assets/94190302/99bf42b5-3704-420a-b103-5fbc44bdf019)

_In the filter, we can filter out 200-OK responses and see the data of the website._

_We can also see metadata of the file being transferred in the form of hash in the UDP filter_

![image](https://github.com/giridharan-6701/Analyzing_Decentralized_Protocol/assets/94190302/2df4f8c3-2118-466c-a266-3a6717f2d3ef)

***Try to export the 20% of data you have captured as traffic in Wireshark while downloading filesin Torrent.***

![image](https://github.com/giridharan-6701/Analyzing_Decentralized_Protocol/assets/94190302/ee68e0d4-451d-4a58-8830-f5754f0486e3)

***After the Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic.***

_Seeders mainly upload pieces of the file to other peers, and the uploading traffic is usually more consistent_

![image](https://github.com/giridharan-6701/Analyzing_Decentralized_Protocol/assets/94190302/09feacd0-d509-45ca-ba69-1774fc1ee1aa)

