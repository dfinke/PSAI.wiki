---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/api-reference/runs/listRunSteps
schema: 2.0.0
---

# Get-OAIRunStep

## SYNOPSIS
Retrieves the run steps for a specific thread and run ID.

## SYNTAX

```
Get-OAIRunStep [-ThreadId] <Object> [-RunId] <Object> [[-Limit] <Object>] [[-Order] <Object>]
 [[-After] <Object>] [[-Before] <Object>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Get-OAIRunStep function retrieves the run steps for a specific thread and run ID.
It allows you to specify optional parameters such as the number of steps to retrieve, the order in which the steps should be sorted, and filters based on timestamps.

## EXAMPLES

### EXAMPLE 1
```
Get-OAIRunStep -threadId 123 -runId 456
Retrieves the run steps for thread ID 123 and run ID 456.
```

### EXAMPLE 2
```
Get-OAIRunStep -threadId 123 -runId 456 -limit 50 -order 'asc' -after '2022-01-01T00:00:00Z'
Retrieves the first 50 run steps in ascending order that occurred after January 1, 2022.
```

## PARAMETERS

### -ThreadId
The ID of the thread for which to retrieve the run steps.
This parameter is mandatory.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -RunId
The ID of the run for which to retrieve the steps.
This parameter is mandatory.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Limit
The maximum number of steps to retrieve.
The default value is 20.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: 20
Accept pipeline input: False
Accept wildcard characters: False
```

### -Order
The order in which the steps should be sorted.
Valid values are 'asc' (ascending) and 'desc' (descending).
The default value is 'desc'.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: Desc
Accept pipeline input: False
Accept wildcard characters: False
```

### -After
Retrieve steps that occurred after which is an object ID that defines your place in the list.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Before
Retrieve steps that occurred before which is an object ID that defines your place in the list.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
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

[https://platform.openai.com/docs/api-reference/runs/listRunSteps](https://platform.openai.com/docs/api-reference/runs/listRunSteps)

