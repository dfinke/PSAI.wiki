---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/api-reference/assistants/modifyAssistant
schema: 2.0.0
---

# Wait-OAIOnRun

## SYNOPSIS
Waits for a run to complete in an Azure Machine Learning service workspace.

## SYNTAX

```
Wait-OAIOnRun [[-Run] <Object>] [[-Thread] <Object>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Wait-OAIOnRun function waits for a run to complete in an Azure Machine Learning service workspace.
It continuously checks the status of the run and sleeps for a short duration until the run is no longer in the 'queued' or 'in_progress' state.

## EXAMPLES

### EXAMPLE 1
```
$run = Get-OAIRunItem -ThreadId $thread.id -RunId $run.id
Wait-OAIOnRun -Run $run -Thread $thread
```

## PARAMETERS

### -Run
The run object representing the run to wait for.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Thread
The thread object representing the thread associated with the run.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ProgressAction
{{ Fill ProgressAction Description }}

```yaml
Type: ActionPreference
Parameter Sets: (All)
Aliases: proga

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS
