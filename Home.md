# F#: Refactoring to Testable Code

## Objectives

* To demonstrate how to create a "real-life" application feature in F#.  
* Real-life meaning that it has the following:
  * "IO" dependencies (database, API calls, sending emails, etc.)
  * Business logic that makes decisions on the external data
  * Works with "async" calls
* To show how to develop a "progressively testable" feature in F#
** Progressively testable meaning: Can be easily refactored to be testable if/when needed
* To show comparable fully-testable C# and F# implementations side-by-side

## TradeMinder Demo Specs
* Create a console app that notifies a user if a given stock price is above or below a user defined threshold.​
  * User defined thresholds are stored in a local Sqlite database (management of stock thresholds not covered).
  * Stock prices will be checked via a web API.​
  * Messaging is stubbed out to only write to console.​

# C# - Solution Layout


# C# - Program.cs
```
using System;
using TradeMinderCSharp.Services;

namespace TradeMinderCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            if (args.Length == 2)
            {
                var symbol = args[0];
                var email = args[1];

                var notifier = new StockThresholdNotifier(
                    new Database(new Config()),
                    new StockApi(),
                    new MessageService());

                notifier.CheckStock(symbol, email).Wait();
            }
            else
            {
                Console.WriteLine("Invalid args.  Expected: 'TradeMinderCSharp.exe MSFT jmarr@microdesk.com'");
            }
        }
    }
}

```
Notes:
* This is the "composition root"
* Dependencies are instantiated and then injected into the feature class
