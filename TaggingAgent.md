## Description

This sample implements a [SmtpReceiveAgent](https://learn.microsoft.com/en-us/exchange/client-developer/transport-agents/how-to-create-an-smtpreceiveagent-transport-agent-for-exchange-2013).
This code executes when the message has been received from the Transport Front-End; it has to execute early in the Transport Pipeline as otherwise Exchange could reject the message (Directory-Based Edge Blocking) given the recipient address would not exist.

## Business Challenge

This agent implements Plus Addressing in Exchange Server. This feature is available in Exchange On-Line but is not available in Exchange Server.
The official documentation for Exchange Online, as a reference, can be found on [here](https://learn.microsoft.com/en-us/exchange/recipients-in-exchange-online/plus-addressing-in-exchange-online).

Plus addressing simply allows an existing address, such as someone@domain to receive messages on the address someone+tag@domain.

Given the address with the tag wouldn't exist in the Exchange, Exchange Server would naturally reject the message; with this agent such behaviour is overridden and the P1 header (used for routing the message) it overwritten to allow identifying the correct mailbox and allowing the message to be delivered.

The address is willingly not updated in the P2 header (the message itself, what you'd see in TO/CC/BCC in Outlook or OWA) as in this way the recipient could create Inbox Rules that acts based on the tag presence.

Let's assume a user is assigned the address employee@contoso.com, and wants to be able to use a different address when subscribing to newsletter, such as employee+news@contoso.com and use instead the address employee+important@contoso.com for receiving messages that are crucial for them. By enabling this transport agent, the user would be able to receive such messages sent to the tagged email addressed. The employee could also create inbox rules, for example, that would move to Junk Mail folder the messages sent to employee+news@contoso.com while another rule could flag messages sent to employee+important@contoso.com.

## Installation

* Copy the DLL to the server (i.e. F:\Transport Agents\); Make sure the Exchange accounts have access to the folder
* Install the transport agent
> Install-TransportAgent -Name TaggingAgent -TransportAgentFactory "TransportAgents.TaggingAgent" -AssemblyPath "F:\Transport Agents\TransportAgents.dll"
* Enable the chosen Transport Agent
> Enable-TransportAgent TaggingAgent
* Exit from Exchange Management Shell
* Restart the MSExchangeTransport service
> Restart-Service MSExchangeTransport

## Removal

* Disable the chose agent
> Disable-TransportAgent TaggingAgent
* Remove the agent
> Uninstall-TransportAgent TaggingAgent
* Exit from Exchange Management Shell
* Restart the MSExchangeTransport service
> Restart-Service MSExchangeTransport