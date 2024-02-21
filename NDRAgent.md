## Description

This sample implements a [RoutingAgent](https://learn.microsoft.com/en-us/previous-versions/office/exchange-server-api/aa564421(v=exchg.150)).
This code executes when the message has been received from the Transport Front-End, put into the queue and is in the process of being categorized by the Hub Transport service.

## Business Challenge

The purpose of this agent is to drop certain Non-Delivery Report (NDR) and prevent them from being sent to mailboxes. This was originally written to prevent delivery status notification with code "554 5.2.2 mailbox full" to be delivered. It has then been changed to drop (from the transport pipeline) NDR whose message contains "DELETE". This DROP event will appear in the Message Tracking Log as performed by "NDRRoutingAgent".

## Installation

* Copy the DLL to the server (i.e. F:\Transport Agents\); Make sure the Exchange accounts have access to the folder
* Install the transport agent
> Install-TransportAgent -Name NDRAgent -TransportAgentFactory "TransportAgents.NDRAgent" -AssemblyPath "F:\Transport Agents\TransportAgents.dll"
* Enable the chosen Transport Agent
> Enable-TransportAgent NDRAgent
* Exit from Exchange Management Shell
* Restart the MSExchangeTransport service
> Restart-Service MSExchangeTransport

## Removal

* Disable the chose agent
> Disable-TransportAgent NDRAgent
* Remove the agent
> Uninstall-TransportAgent NDRAgent
* Exit from Exchange Management Shell
* Restart the MSExchangeTransport service
> Restart-Service MSExchangeTransport