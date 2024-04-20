---
external help file: PSAI-help.xml
Module Name: psai
online version: https://platform.openai.com/docs/api-reference/threads/getThread
schema: 2.0.0
---

# Invoke-OAIBeta

## SYNOPSIS
Invokes an OpenAI API endpoint using the OpenAI-Beta header.

## SYNTAX

```
Invoke-OAIBeta [[-Uri] <Object>] [[-Method] <Object>] [[-Body] <Object>] [[-ContentType] <Object>]
 [[-OutFile] <Object>] [-NotOpenAIBeta] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Invoke-OAIBeta function is used to send requests to an OpenAI API endpoint.
It supports various parameters such as the URI, HTTP method, request body, content type, output file, and more.

## EXAMPLES

### EXAMPLE 1
```
Invoke-OAIBeta -Uri 'https://api.openai.com/v1/endpoint' -Method 'GET' -OutFile 'response.json'
```

This example sends a GET request to the specified API endpoint and saves the response content to a file named 'response.json'.

## PARAMETERS

### -Uri
Specifies the URI of the OpenAI API endpoint.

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

### -Method
Specifies the HTTP method to be used for the request (e.g., GET, POST, PUT, DELETE).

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

### -Body
Specifies the request body to be sent with the API request.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ContentType
Specifies the content type of the request body.
The default value is 'application/json'.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: Application/json
Accept pipeline input: False
Accept wildcard characters: False
```

### -OutFile
Specifies the path to save the response content to a file.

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

### -NotOpenAIBeta
If specified, removes the 'OpenAI-Beta' header from the request.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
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
