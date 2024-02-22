## Description

This sample implements a [RoutingAgent](https://learn.microsoft.com/en-us/previous-versions/office/exchange-server-api/aa564421(v=exchg.150)).
This code executes when the message has been received from the Transport Front-End, put into the queue and is in the process of being categorized by the Hub Transport service.

## Business Challenge

This agent was written to intercept messages directed to a given sender which might no longer exist in the organization or which is going to be deprecated. An example could be a mailbox used for a project or an employee leaving the organization. The same could be used for intercepting messages to non-existing addresses (such as No-Reply).

The agent sends an-auto-response, but could also generate a Non-Delivery Report when the above condition is met.

## Logging

This Transport Agent implements Event Logging for its operation. This has been chosen at it diminishes the chances of crashing the transport service in scenarios such as when a log file (if logging to text) could be locked by another process (i.e. anti-virus) or not accessible (i.e. missing permissions or non-existing path).

Event Logs would be recorded in the Application Event Log on the server; the agent would try to register a Source matching its name (AutoResponderAgent), if this is not possible it will try to fall back on the DLL name (TransportAgents) and, in case that is not possible as only applications running elevated has the privilege to do so, will fall back to logging entries as "Application" which should be already present and registered.

If you want to make sure the Transport Agent is capable or logging events under its own, separate, source for a quicker identification of the relevant events, please create the source manually on an elevated PowerShell prompt. 

This can be done with the following command.
> New-EventLog -LogName Application -Source AutoResponderAgent

Alternatively, if you want all different agents to log theri events on a single source, you can create the TransportAgents one as follows.
> New-EventLog -LogName Application -Source TransportAgents

![image](https://github.com/kavejo/TransportAgents/assets/12033435/e4df253d-61b9-4d6e-b11a-0175121dd88c)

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