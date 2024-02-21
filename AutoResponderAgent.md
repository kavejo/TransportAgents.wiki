## AutoResponderAgent

This sample implements a [RoutingAgent](https://learn.microsoft.com/en-us/previous-versions/office/exchange-server-api/aa564421(v=exchg.150)).
This code executes when the message has been received from the Transport Front-End, put into the queue and is in the process of being categorized by the Hub Transport service.

## Business Challenge

This agent was written to intercept messages directed to a given sender which might no longer exist in the organization or which is going to be deprecated. An example could be a mailbox used for a project or an employee leaving the organization. The same could be used for intercepting messages to non-existing addresses (such as No-Reply).

The agent sends an-auto-response, but could also generate a Non-Delivery Report when the above condition is met.

## Installation

* Copy the DLL to the server (i.e. F:\Transport Agents\); Make sure the Exchange accounts have access to the folder
* Install the transport agent
> Install-TransportAgent -Name AutoResponderAgent -TransportAgentFactory "TransportAgents.AutoResponderAgent" -AssemblyPath "F:\Transport Agents\TransportAgents.dll"
* Enable the chosen Transport Agent
> Enable-TransportAgent AutoResponderAgent
* Exit from Exchange Management Shell
* Restart the MSExchangeTransport service
> Restart-Service MSExchangeTransport

## Removal

* Disable the chose agent
> Disable-TransportAgent AutoResponderAgent
* Remove the agent
> Uninstall-TransportAgent AutoResponderAgent
* Exit from Exchange Management Shell
* Restart the MSExchangeTransport service
> Restart-Service MSExchangeTransport