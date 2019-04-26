# FAQ

1. How to check I have the correct setup ?
Start mptcpanalyzer with `$ mptcpanalyzer` and then run `checkhealth` at the prompt to check python and wireshark versions.

1. Why packets ids don't match the frame.number from my pcap ?
mptcpanalyzer calls tshark with some rules to filter out packets. You can call `clean_pcap` to export a pcap whose packets will have the same id as the one displayed in mptcpanalyzer.

2. iperf3 reminder:
Normally, the test data is sent from the client to the server, and measures the upload speed of the client.

3. How to customize plots to look better ?
See https://github.com/teto/mptcpanalyzer/wiki/Customize-plots