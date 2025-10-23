# Your PR Review Notes

1. Start with a short summary. Then add inline comments like `src/CalendarApp/CalendarScheduler.cs:87 → <your comment>`.
2. Review the PR. Call out must-fix blockers vs follow-ups, propose a safe rollout, and list tests you'd add.
3. Create a path that would address the issues you've discovered.


# Api.cs
	1. src/CalendarApp/Api.cs:7 → Class should be converted to Controller with proper DI and the CalendarScheduler class should be added in DI
	2. src/CalendarApp/Api.cs:11 → Instead of instantiating the CalendarScheduler class an interface ICalendarScheduler should be injected in the Api constructor.
	3. src/CalendarApp/Api.cs:18-19 → Because start and end property from the request body come from our start and durationMinutes in the dictionary, 
    checks should be made for these 2 keys and if they are empty or not exist in our dictionary, then we should respond with BadRequest.
	4. For the recurrence I would add the following check before we pass the value to the Schedule method: `body.ContainsKey("recurrence") && !string.IsNullOrWhiteSpace(body["recurrence"]) ? body["recurrence"] : "none"`


# CalendarScheduler.cs
	1. src/CalendarApp/CalendarScheduler.cs:13 → Http Client should be extracted to Program.cs and configured there with the appropriate environment variables and base url, then it can be used from DI.
	2. src/CalendarApp/CalendarScheduler.cs:14 → Hardcoded Google token poses security risk. Preferably put as an environment variable or user secret
	3. src/CalendarApp/CalendarScheduler.cs:18 → The Schedule method should be changed to async so that the POST method in the API controller will also be changed to async method.
	4. src/CalendarApp/CalendarScheduler.cs:12 → The purpose of eventsList (of type <object>) is unclear. If we want to store what is sent to Google api, maybe we should use a database, 
	rather than storing it in memory.
	5. src/CalendarApp/CalendarScheduler.cs:21 → Instead of using DateTime.Parse it's better to use TryParseExact on the start date instead to prevent runtime errors.
	6. src/CalendarApp/CalendarScheduler.cs:22 → Duration minutes now is being done with IntParse which is error prone, it's better to use TryParse instead.
	7. src/CalendarApp/CalendarScheduler.cs:21-23 → If the validation for either the start date or duration minutes fails, the Schedule method should stop the execution and return an appropriate error message.
	8. src/CalendarApp/CalendarScheduler.cs:33-34 → For start date and end date always include the timezone (either as offset or in separate timeZone field).
	9. src/CalendarApp/CalendarScheduler.cs:25-29 → I would remove this code and move the checks when we add the recurrence to the payload.
	10. src/CalendarApp/CalendarScheduler.cs:39-40 → If both `count` and `until` are provided while the recurrence is not "none", the method should stop execution and return an error response instructing the user 
	to include only one of those options, according to recurrence rule.
	11. src/CalendarApp/CalendarScheduler.cs:40 → Validate that `until` is in correct format. 
	12. The Http request modified and improved would look like this:

	try
    {
        var content = new StringContent(JsonSerializer.Serialize(payload), Encoding.UTF8, "application/json");
    
        var maxRetries = 3;
        var baseDelay = TimeSpan.FromSeconds(1);
        var retryCount = 0;
    
        while (retryCount <= maxRetries)
        {
            var response = await http.PostAsync($"/calendar/v3/calendars/{CalendarId}/events", content).ConfigureAwait(false);
        
            if (response.IsSuccessStatusCode)
            {
                var responseBody = await response.Content.ReadAsStringAsync();
                return "ok";
            }
        
            var statusCode = (int)response.StatusCode;
        
            // 4xx errors (client errors) - don't retry except 429 (rate limit)
            if (statusCode >= 400 && statusCode < 500)
            {
                if (statusCode == 429 && retryCount < maxRetries) // Rate limited
                {
                    var delay = TimeSpan.FromSeconds(Math.Pow(2, retryCount) * baseDelay.TotalSeconds);
                    await Task.Delay(delay);
                    retryCount++;
                    continue;
                }

                var errorBody = await response.Content.ReadAsStringAsync().ConfigureAwait(false);
                return $"Client Error ({statusCode}): {errorBody}";
            }

            // 5xx errors (server errors) - retry with exponential backoff
            if (statusCode >= 500 && statusCode < 600 && retryCount < maxRetries)
            {
                var delay = TimeSpan.FromSeconds(Math.Pow(2, retryCount) * baseDelay.TotalSeconds);
                await Task.Delay(delay);
                retryCount++;
                continue;
            }

            var finalErrorBody = await response.Content.ReadAsStringAsync();
            return $"Error ({statusCode}): {finalErrorBody}";
        }
    
        return "Max retries exceeded";
    }
    catch (HttpRequestException ex)
    {
        return $"Network error: {ex.Message}";
    }
    catch (TaskCanceledException ex)
    {
        return $"Request timeout: {ex.Message}";
    }
    catch (Exception ex)
    {
        return $"Unexpected error: {ex.Message}";
    }
