## Description

This sample implements a [RoutingAgent](https://learn.microsoft.com/en-us/previous-versions/office/exchange-server-api/aa564421(v=exchg.150)).
This code executes when the message has been received from the Transport Front-End, put into the queue and is in the process of being categorized by the Hub Transport service.

## Business Challenge

This agent was written to intercept messages and insert a custom header. Custom headers have usually a name that starts by "X-", in this sample "X-TOTONI". This code sample could be leveraged to manipulate headers such as:
* Adding new headers to mark specific messages with a customer header, for further processing actions (i.e. via Transport Rules)
* Removing headers, for purposes such as header firewalling
* Editing headers, such as to substitute or sanitize certain header values.

## Installation

* Copy the DLL to the server (i.e. F:\Transport Agents\); Make sure the Exchange accounts have access to the folder
* Install the transport agent
> Install-TransportAgent -Name HeaderAgent -TransportAgentFactory "TransportAgents.HeaderAgent" -AssemblyPath "F:\Transport Agents\TransportAgents.dll"
* Enable the chosen Transport Agent
> Enable-TransportAgent HeaderAgent
* Exit from Exchange Management Shell
* Restart the MSExchangeTransport service
> Restart-Service MSExchangeTransport

## Removal

* Disable the chose agent
> Disable-TransportAgent HeaderAgent
* Remove the agent
> Uninstall-TransportAgent HeaderAgent
* Exit from Exchange Management Shell
* Restart the MSExchangeTransport service
> Restart-Service MSExchangeTransport