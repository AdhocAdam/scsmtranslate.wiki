# This walk through is currently in development

**How the solution was built**

The general idea here is we need a way to kick off Action Log notifications to the Affected or Assigned User and _optionally_ perform language translation when the language of the comment is different than that of the other party per their SCSM Locale setting. The initial thought process to this whole thing was as follows:

1. Need to trigger a WF when a Comment is added to the Action Log (doable in the Authoring Tool)
2. Need to trigger some custom logic on that event (doable in the Authoring Tool with a PowerShell step)
3. If the Comment Language Code is the same the Assigned/Affected User Language notify as usual. If it's different, [submit to Azure](https://github.com/AdhocAdam/smletsexchangeconnector/issues/140), create a New Action Log Entry (e.g. [Add-ActionLogEntry from the SMLets Exchange Connector](https://github.com/AdhocAdam/smletsexchangeconnector/issues/62)) with the translated comment, and notify on the translated comment.
4. Need to send the email to the Affected User/Assigned To but won't be able to use PowerShell's Send-MailMessage as everyone's environment is different/it would introduce something very hardcoded

So this is rather problematic as while most of those steps can be acclomplished in the Authoring tool, "most" isn't good enough for a final solution. Which means we have to turn to a C# based workflow with the SCSM SDK.

So the first course of action to understanding all of this was creating an empty management pack in the SCSM Console and creating a Subscription based on when a Comment is added to the Analyst Action Log. After all, the GUI would build the entire MP/XML structure so we can export it and examine. While it wouldn't paint the whole picture, it should tell us something about how Step 4 should theoretically work. Like any MP created in the console, it has the standard references and language section. But the part that stood out was the actual workflow section.

```xml
<AssemblyName>Microsoft.EnterpriseManagement.Notifications.Workflows.dll</AssemblyName>
<WorkflowTypeName>Microsoft.EnterpriseManagement.Notifications.Workflows.SendNotificationsActivity</WorkflowTypeName>
<WorkflowParameters>
    <WorkflowParameter Name="SubscriptionId" Type="guid">$MPElement$</WorkflowParameter>
    <WorkflowArrayParameter Name="DataItems" Type="string">
    <Item>$Data/.$</Item>
    </WorkflowArrayParameter>
    <WorkflowArrayParameter Name="InstanceIds" Type="string">
    <Item>$Data/BaseManagedEntityId$</Item>
    </WorkflowArrayParameter>
    <WorkflowArrayParameter Name="TemplateIds" Type="string">
    <Item>2ab27605-d3df-2426-825b-7eb1bef363e5</Item>
    </WorkflowArrayParameter>
    <WorkflowArrayParameter Name="PrimaryUserList" Type="string">
    <Item>b7d24f94-6285-44be-ad90-ca06dff0749e</Item>
    </WorkflowArrayParameter>
    <WorkflowArrayParameter Name="PrimaryUserRelationships" Type="string">
    <Item>
    $Context/Path[Relationship='CustomSystem_WorkItem_Library!System.WorkItemHasCommentLog' SeedRole='Target' TypeConstraint='CustomSystem_WorkItem_Library!System.WorkItem']/Path[Relationship='CustomSystem_WorkItem_Library!System.WorkItemRequestedByUser' TypeConstraint='CustomSystem_Library!System.User']$
    </Item>
    </WorkflowArrayParameter>
</WorkflowParameters>
<RetryExceptions />
<RetryDelaySeconds>60</RetryDelaySeconds>
<MaximumRunningTimeSeconds>7200</MaximumRunningTimeSeconds>
```

This whole section feels pretty telling. Not only are there 5 Workflow parameters, but they call a stock Microsoft SCSM DLL (AssemblyName) and a dedicated function/workflow (WorkflowTypeName) within it. Given my only experience [tying an MP to a DLL is through SMlets Exchange Connector Admin Settings UI](https://github.com/AdhocAdam/smletsexchangeconnector/blob/c7a5decc11f1cac0caeb1d00f23b1961f1fbcdd1/ManagementPack/2016/SMLets.Exchange.Connector/Settings.mpx#L1119-L1128) this whole syntax felt rather familiar.