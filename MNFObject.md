All business objects in the Meniga SDK inherit from MNFObject and share some common state. This includes, among other things, JSON (de)serialization, request construction, maintaining mutable state and a common identifier property.
Except in rare cases all business objects can be identified from each other with this property. It is unique between objects of the same type and can be used as part of requests where specified.

Lastly all objects have a state handling mechanism. We have a *dirty* property indicating whether an objects mutable property has been altered and therefore needs to be saved to the server or reverted to a previous state. We have a 'deleted' property indicating if an object has been deleted from the server and therefore is no longer valid. Any API operations performed on a deleted object will return an error. We have an 'isNew' property which indicates whether an object has been created by the user. Performing api operations, beyond saving, on a newly created object which does not exist on the server is not allowed and will return an error.
Several objects implement a class method for creation with varying parameters which is prefixed with *createWith...*. If such method is exposed by the object, this should be used for creation and not *init* instance method.
You can also revert an object. Reverting an object restores its state to the last valid state received from the server.

## MNFFeed
The activity feed provides a way of collecting useful information on a user's finances in a single API call. The feed is comprised of an array of feed items which each can represent different objects in the feed such as transactions, user events and offers.

### Fetch the feed
```objectivec
NSDate *fromDate = [NSDate dateWithIntervalSinceNow:-30*24*60*60]; //30 days since now.
NSDate *toDate = [NSDate date];

[MNFFeed fetchFromDate:fromDate toDate:toDate skip:nil take: nil withCompletion:^(MNFFeed *feed, NSError *error) {
  if(error == nil){
    NSLog(@"This is our feed: %@",feed);
  }
}];
```

### Appending days to the feed
```objectivec
\\From the previous example we can now append the next 30 days to the feed.
[feed appendDays:@30 withCompletion:^(NSError *error) {
  if(error == nil) {
    NSLog(@"We now have 60 days worth of data in our feed");
    NSLog(@"Our from date is now 60 days since the to date: %@",feed.from);
  }
}];
```

### Fetch the feed with pagination
```objectivec
NSDate *fromDate = [NSDate dateWithIntervalSinceNow:-365*24*60*60]; \\Fetch the feed for the past year
NSDate *toDate = [NSDate date];

//Now we fetch the feed but only the first 20 items in the time period.
[MNFFeed fetchFromDate:fromDate toDate:toDate skip:@0 take:20 withCompletion:^(MNFFeed *feed, NSError *error) {
  if(error == nil) {
    NSLog(@"This is our feed: %@",feed);
    if (feed.hasMorePages) {
      NSLog(@"This feed has more pages to fetch");
    }
  }
}];
```

### Appending pages to the feed
```objectivec
//In the previous example we fetch the first 20 items in a years worth of feed.
//Now we append the next 20 items
[feed appendNextPageWithCompletion:^(NSError *error) {
  if(error == nil) {
    NSLog(@"Our feed now has 40 items");
  }
}];
```
### Getting the next page
```objectivec
//Or we can replace the items in the feed with the next 20 items.
[feed nextPageWithCompletion:^(NSError *error) {
  if (error == nil) {
    NSLog(@"Our feed now has the next 20 items");
  }
}];
```

### Getting the previous page
```objectivec
//And we can go back to fetch the previous 20 items.
[feed prevPageWithCompletion:^(NSError *error) {
  if (error == nil) {
    NSLog(@"Our feed now has the first 20 items");
  }
}];
```

### Refreshing the feed
```objectivec
[feed refreshFromServerFromDate:feed.from toDate:feed.to withCompletion:^(NSError *error) {
  if(error == nil) {
    NSLog(@"Our feed has now been refreshed with the must current data from the server");
  }
}];
```

### Grouping
```objectivec
[feed groupByDate];
//All the feed items in the feed have now been grouped by date into MNFFeedItemGroup objects.
```

### Feed items
```objectivec
MNFFeedItem *feedItem = [feed.feedItems firstObject];
NSLog(@"This is the first feed item in our feed: %@",feedItem);

//We now want to find out what this feed item represents, f.x. a transaction or a user event.
if ([feedItem.model isKindOfClass:[MNFTransaction class]]) {
  NSLog(@"This feed item represents a transaction");
  MNFTransaction *transaction = (MNFTransaction*)feedItem.model;
  NSLog(@"This is our transaction: %@",transaction);
}
else if ([feedItem.model isKindOfClass:[MNFUserEvent class]]) {
  NSLog(@"This feed item represents a user event");
  MNFUserEvent *userEvent = (MNFUserEvent*)feedItem.model;
  NSLog(@"This is our user event: %@",userEvent);
}
```

## MNFTransaction
Transactions are the heart of the Meniga solution. Therefore we provide a robust and flexible API of querying transactions in different ways from the Meniga API.
The Meniga SDK provides ability to get, create, update, refresh and delete transactions.

### Fetch a single transaction with id
```objectivec
[MNFTransaction fetchWithId:@(123) completion:^(MNFTransaction *_Nullable transaction, NSError *_Nullable error){
  if(error == nil){
    NSLog(@"This is our transaction: %@",transaction);
  }
  }];
```
### Create a transaction
```objectivec
[MNFTransaction createTransactionWithDate:date text:text amount:amount categoryId:categoryId setAsRead:@(YES) completion:^(MNFTransaction *_Nullable transaction, NSError *_Nullable error){
  if(error == nil){
    NSLog(@"This is the transaction we just created: %@",transaction);
  }
  }];
```
### Save a transaction
```objectivec
transaction.text = @"changed transaction text";
//We have changed a mutable property on the transaction.
[transaction saveWithCompletion:^(NSError *_Nullable error){
  if (error == nil) {
    //Our changes have now been saved to the server.
  }
  else {
    //Trying to save to the server failed.
    //The transaction is now marked dirty indicating that it is not in sync with the server data.
  }
  }];
```

### Delete a transaction
```objectivec
[transaction deleteTransactionWithCompletion:^(NSError *_Nullable error){
  if (error == nil){
    //Our transaction has now been deleted from the server.
    //The transaction is now marked deleted and you should deallocate it. Any further api operations on this transaction are not allowed and will cause an error.
  }
  else {
    //Trying to delete from the server failed.
    //The transaction still exists in the server database and you can expect the error object for possible cause to the failure.
  }
  }];
```

### Refresh a transaction
```objectivec
[transaction refreshWithCompletion:^(NSError *_Nullable error){
  if (error == nil){
    //Our transaction has now been refreshed with most recent data from the server.
  }
  else {
    //Trying to refresh failed. Our transaction has not changed but we do not know if it has the most recent data.
  }
  }];
```

## MNFTransactionFilter
A transaction filter can be used when fetching transactions. To use a transaction filter create an MNFTransactionFilter object and set the properties you want to filter by.

### Creating a filter
```objectivec
//Create an empty filter
MNFTransactionFilter *filter = [[MNFTransactionFilter alloc] init];

//Filter last ten days
filter.periodFrom = [NSDate dateWithTimeIntervalSinceNow:-10*24*60*60];
filter.periodTo = [NSDate date];

//Filter by category ids
filter.categoryIds = @[@(123),@(234)];

//Filter by minimum amount
filter.amountFrom = @(20);

//Hide excluded transactions
filter.hideExcluded = @(YES);

//Order the transactions by amount
filter.orderBy = @(2);
```
This is just an example of how a filter can be created and then used to fetch transactions. For a full list of possible filter properties see the [iOS SDK API Reference](api.md)

## MNFTransactionPage
A transaction page will simply fetch a list of transactions from the server. You can however determine how many transactions per page you want and what page you want allowing you to skip transactions in the list. You can then fetch the next page which will fetch the next number of transactions or append next page which will fetch the next number of transactions and add them to the ones you already have. You can filter the requested transactions with an MNFTransactionFilter.

### Fetch a transaction page
```objectivec
MNFTransactionFilter *filter = [[MNFTransactionFilter alloc] init];
[MNFTransactionPage fetchWithTransactionFilter:filter page:@(0) transactionsPerPage:@(50) completion:(MNFTransactionPage *_Nullable transactionPage, NSError *_Nullable error){
  if(error == nil){
    NSLog(@"This is our transaction page %@",transactionPage);
  }
  }];
```

### Append next page
```objectivec
[transactionPage appendNextPageWithCompletion:^(NSError *_Nullable error){
  if (error == nil){
    //We have the next page appended to the list.
  }
  else {
    //Fetching the next page failed
  }
  }];
```

### Fetch next page
```objectivec
[transactionPage nextPageWithCompletion:(NSError *_Nullable error){
  if (error == nil){
    //We now have the next page.
  }
  else {
    //Fetching next page failed.
  }
  }];
```

### Refresh transaction page
```objectivec
[transactionPage refreshWithCompletion:(NSError *_Nullable error){
  if (error == nil){
    //The transaction page is refreshed with the most recent data
  }
  else {
    //Refreshing failed.
  }
  }];
```

### Refresh transaction page locally
Refreshing locally checks if the transactions in the page have changed dates and need to be reordered.
```objectivec
NSError *error;
[transactionPage refreshTransactionListWithError:&error];
if(error == nil){
  NSLog(@"Refresh successful");
}
```

###Grouping
The transactions page can access the transactions grouped by date or category. These methods will return an array of MNFTransactionGroup objects.

### Group by date
```objectivec
transactionPage.transactionsGroupedByDate
```

### Group by category
```objectivec
transactionPage.transactionsGroupedByCategory
```

## MNFTransactionSeries
An MNFTransactionSeries can be used when you want to aggregate transaction data. To fetch a series an MNFTransactionSeriesFilter must be created.

### Fetch transaction series
```objectivec
MNFTransactionSeriesFilter *seriesFilter = [[MNFTransactionSeriesFilter alloc] init];
[MNFTransactionSeries fetchTransactionSeriesWithTransactionSeriesFilter:filter completion:^(NSArray <MNFTransactionSeries *> *_Nullable transactionSeries, NSError *_Nullable error){
  NSLog(@"These are our transaction series %@",transactionSeries);
  }];
```

## MNFTransactionSeriesFilter
In order to fetch transaction series a transaction series filter must be used. Transaction filters are used to construct a series filter.

```objectivec
//Create an empty transaction series filter
MNFTransactionSeriesFilter *seriesFilter = [[MNFTransactionSeriesFilter alloc] init];

//Create a transaction filter to filter a subset of all your transactions and set it to the series filter
//Here we will filter out transaction by a single category
MNFTransactionFilter *filter = [[MNFTransactionFilter alloc] init];
filter.categoryIds = @[@(123)];
seriesFilter.transactionFilter = filter;

//Set the time resolution
seriesFilter.timeResolution = @"Month";

//Set whether the series should be over time
seriesFilter.overTime = @YES;

//Set whether the series should return the transactionIds of the aggregated transactions
seriesFilter.includeTransactionIds = @NO;

//Set whether the series should return the aggregated transactions themselves.
seriesFilter.includeTransactions = @NO;

//Now you must create at least one series selector. How many transaction series you receive is determined by the number of series selectors you create.

//Create one empty transaction filter to return aggregation over the entire subset.
MNFTransactionFilter *selectorOne = [[MNFTransactionFilter alloc] init];

//Create another one to return aggregation for a single merchant.
MNFTransactionFilter *selectorTwo = [[MNFTransactionFilter alloc] init];
selectorTwo.merchantIds = @[@(10)];

//Create a third one to return aggregation for a single account.
MNFTransactionFilter *selectorThree = [[MNFTransactionFilter alloc] init];
selectorThree.accountIds = @[@(23)];

//Set the series selectors
seriesFilter.seriesSelectors = @[selectorOne,selectorTwo,selectorThree];

//Now you're ready to fetch transaction series
```
For a full list of possible filter properties see the [iOS SDK API Reference](api.md)

## MNFTransactionRule
You can set rules to your transactions determining how they are categorized, if they should be excluded from budget etc.

### Fetch a single transaction rule
```objectivec
[MNFTransactionRule fetchRuleWithId:@1 completion:(MNFTransactionRule *_Nullable rule, NSError *_Nullable error){
  if (error == nil) {
    NSLog(@"This is our transaction rule %@",rule);
  }
  }];
```

### Fetch a list of rules
```objectivec
[MNFTransactionRule fetchRulesWithCompletion:(NSArray <MNFTransactionRule*> *_Nullable transactionRules, NSError *_Nullable error){
  if (error == nil) {
    NSLog(@"These are our transaction rules %@",transactionRules);
  }
  }];
```

### Save a rule
```objectivec
rule.name = @"changed name";
[rule saveWithCompletion:(NSError *_Nullable error){
  if (error == nil) {
    //Our changes have now been saved to the server.
  }
  else {
    //Trying to save to the server failed.
    //The rule is now marked dirty indicating that it is not in sync with the server data.
  }
  }];
```

### Create a rule
```objectivec
MNFTransactionRule *rule = [[MNFTransactionRule alloc] init];
rule.name = @"new rule";
rule.textCriteria = @"criteria";
rule.amountLimitTypeCriteria = @0;
rule.amountLimitSignCriteria = @1;
rule.amountCriteria = @100;
rule.accountCategoryCriteria = @2;
rule.commentAction = @"affected by rule";
rule.categoryIdAction = @123;

[rule saveWithCompletion:(NSError *_Nullable error){
  if (error == nil) {
    //Our rule has now been created on the server.
  }
  else {
    //Trying to create rule failed.
    //The rule is marked isNew indicating that it does not exist on the server.
  }
  }];
```

### Delete a rule
```objectivec
[rule deleteWithCompletion:(NSError *_Nullable error){
  if (error == nil){
    //Our rule has now been deleted from the server.
    //The rule is now marked deleted and you should deallocate it. Any further api operations on this rule are not allowed.
  }
  else {
    //Trying to delete from the server failed.
    //The rule still exists in the server database and you can continue to work with it.
  }
  }];
```

### Refresh a rule
```objectivec
[rule refreshWithCompletion:(NSError *_Nullable error){
  if (error == nil){
    //Our rule now has the most up to date data from the server.
  }
  else {
    //Trying to refresh failed. Our rule has not changed but we do not know if it has the most recent data.
  }
  }];
```

## MNFComment
You can find comments attached to a transaction when you fetch a transaction. You can then save or delete a comment directly on a comment object.

### Saving a comment
```objectivec
MNFComment *comment = [transaction.comments firstObject];
comment.comment = @"changed comment";
[comment saveWithCompletion:(NSError *_Nullable error){
  if (error == nil) {
    //Our changes have now been saved to the server.
  }
  else {
    //Trying to save to the server failed.
    //The comment is now marked dirty indicating that it is not in sync with the server data.
  }
  }];
```

### Deleting a comment
```objectivec
[comment deleteCommentWithCompletion:(NSError *_Nullable error){
  if (error == nil){
    //Our comment has now been deleted from the server.
    //The comment is now marked deleted and you should deallocate it. Any further api operations on this comment are not allowed.
  }
  else {
    //Trying to delete from the server failed.
    //The comment still exists in the server database and you can continue to work with it.
  }
  }];
```

##MNFTag
When you post a comment on a transaction that includes a hashtag ('#') that word becomes a tag. Tags are shared between transactions and you can fetch them to see what tags you've used on your transactions.

### Fetching a single tag
```objectivec
[MNFTag fetchWithId:@1 completion:(MNFTag *_Nullable tag, NSError *_Nullable error){
  if (error == nil) {
    NSLog(@"This is our tag %@",tag);
  }
  }];
```

### Fetching all tags
```objectivec
[MNFTag fetchTagsWithCompletion:(NSArray <MNFTag*> *_Nullable tags, NSError *_Nullable error){
  if (error == nil) {
    NSLog(@"These are all my tags %@",tags);
  }
  }];
```

### Fetching popular tags
```objectivec
[MNFTag fetchPopularTagsWithCount:@10 completion:(NSArray <MNFTag*> *_Nullable tags, NSError *_Nullable error){
  if (error == nil) {
    NSLog(@"These are my top ten most popular tags %@",tags);
  }
  }];
```

## MNFAccount
Your accounts are represented by MNFAccount and its supporting objects. They can be fetched, updated, deleted and refreshed.

### Fetch an account
```objectivec
[MNFAccount fetchWithId:@(123) completion:^(MNFAccount *_Nullable account, NSError *_Nullable error){
  if(error == nil){
    NSLog(@"This is our account %@",account);
  }
  }];
```

### Fetch a list of accounts
```objectivec
[MNFAccount fetchAccountsWithCompletion:^(NSArray <MNFAccount *> *_Nullable accounts, NSError *_Nullable error){
  if(error == nil){
    NSLog(@"These are our accounts %@",accounts);
  }
  }];
```

### Save an account
```objectivec
account.name = @"changed account name";
[account saveWithCompletion:^(NSError *_Nullable error){
  if (error == nil) {
    //Our changes have now been saved to the server.
  }
  else {
    //Trying to save to the server failed.
    //The account is now marked dirty indicating that it is not in sync with the server data.
  }
  }];
```

### Delete an account
```objectivec
[account deleteAccountWithCompletion:^(NSError *_Nullable error){
  if (error == nil){
    //Our account has now been deleted from the server.
    //The account is now marked deleted and you should deallocate it. Any further api operations on this account are not allowed.
  }
  else {
    //Trying to delete from the server failed.
    //The account still exists in the server database and you can continue to work with it.
  }
  }];
```

### Refresh an account
```objectivec
[account refreshWithCompletion:^(NSError *_Nullable error){
  if (error == nil){
    //Our account now has the most up to date data from the server.
  }
  else {
    //Trying to refresh failed. Our account has not changed but we do not know if it has the most recent data.
  }
  }];
```

## MNFNetworthAccount
To get an overview of your net worth you use net worth accounts. Some accounts are automatically generated from your data such as your savings and credit accounts. You cannot alter these accounts through the net worth API. Others such as a car, a house, your mortgage which represent your assets and liabilities you can create yourself to fill in the details of your net worth. These can be altered as you see fit.

### Create a net worth account
```objectivec
[MNFNetworthAccount createWithInitialBalance:initialBalance balance:balance accountIdentifier:accountIdentifier displayName:displayName networthType:_networthType initialBalanceDate:_inititalDate completion:^(NSError * _Nullable error) {
    if (error == nil) {
      //You have successfully created a net worth account.
    }
    else {
      //Net worth account creation failed.
    }
    }];
```

### Fetch a list of net worth accounts
```objectivec
[MNFNetworthAccount fetchWithStartDate:_startDate endDate:_endDate completion:^(NSArray * _Nullable result, NSError * _Nullable error) {
    if (error == nil) {
        NSLog(@"These are our net worth accounts %@",result);
    }
    }];
```

### Fetch a summary of net worth accounts
Fetching a summary of net worth accounts fetches a list of net worth accounts with interpolated data where data is missing. This provides a summary and comparison of all your net worth accounts and is useful for many applications such as presenting the data in a graph.
```objectivec
[MNFNetworthAccount fetchSummaryWithStartDate:_startDate endDate:_endDate completion:^(NSArray * _Nullable result, NSError * _Nullable error) {
    if (error == nil) {
        NSLog(@"These are our net worth accounts %@",result);
    }
    }];
```

### Fetch first entry date
```objectivec
[MNFNetworthAccount firstEntrydateWithExcludedAccounts:NO completion:(NSDate *_Nullable result, NSError *_Nullable error){
    if (error == nil) {
      NSLog(@"This is the first entry date %@",result);
    }
    }];
```

### Fetch networth types
```objectivec
[MNFNetworthAccount fetchNetworthTypesWithCompletion:(NSArray <MNFAccountType *> *_Nullable accountTypes, NSError *_Nullable error){
  if (error == nil) {
    NSlog(@"These are the account types %@",accountTypes);
  }
  }];
```

### Save an account
```objectivec
account.name = @"changed account name";
[account saveWithCompletion:^(NSError *_Nullable error){
  if (error == nil) {
    //Our changes have now been saved to the server.
  }
  else {
    //Trying to save to the server failed.
    //The account is now marked dirty indicating that it is not in sync with the server data.
  }
  }];
```

### Delete an account
```objectivec
[account deleteAccountWithCompletion:^(NSError *_Nullable error){
  if (error == nil){
    //Our account has now been deleted from the server.
    //The account is now marked deleted and you should deallocate it. Any further api operations on this account are not allowed.
  }
  else {
    //Trying to delete from the server failed.
    //The account still exists in the server database and you can continue to work with it.
  }
  }];
```

### Add balance history
```objectivec
MNFNetworthBalanceHistory *balancehistory = [[MNFNetworthBalanceHistory alloc]init];
balancehistory.balance = amount;
balancehistory.balanceDate = self.date;

[networthAccount addBalanceHistory:balancehistory completion:^(NSError * _Nullable error) {
    if (error == nil){
      //We've successfully added a balance history to this account
    }
}];
```

## MNFCategory
Categories are an integral part of the Meniga solution. Each transaction is categorized and marked with a categoryId. An MNFCategory provides further information on each category. A user can also create his own categories. The distinction between user created categories and system created categories is made with the 'isSystemCategory' property. Trying to change the mutable properties on a system created category will be denied and an error will be logged. Categories also have a children categories property allowing you to have categories in a two tier category tree.

### Fetch a category
```objectivec
[MNFCategory fetchWithId:@(123) culture:@"EN" completion:^(MNFCategory *_Nullable category, NSError *_Nullable error){
  if(error == nil){
    NSLog(@"This is our category %@",category);
  }
  }];
```

### Fetch a list of categories
```objectivec
[MNFCategory fetchCategoriesWithCulture:@"EN" completion:^(NSArray <MNFCategory *> *_Nullable categories, NSError *_Nullable error){
  if(error == nil){
    NSLog()@"These are our categories %@",categories);
  }
  }];
```

### Fetch a category tree
```objectivec
[MNFCategory fetchCategoryTreeWithCulture:@"EN" completion:(NSArray <MNFCategory *> *_Nullable categories, NSError *_Nullable error){
  if(error == nil){
    NSLog(@"This is our category tree %@",categories);
  }
  }];
```

### Create a category
```objectivec
[MNFCategory createUserCategoryWithName:@"name" isFixedExpense:@(NO) categoryType:@(0) parentCategoryId:@(123) completion:^(MNFCategory *_Nullable category, NSError *_Nullable error){
  if(error == nil){
    NSLog(@"This is our newly created category %@",category);
  }
  }];
```

### Save a category
```objectivec
category.name = @"changed category name";
[category saveWithCompletion:^(NSError *_Nullable error){
  if (error == nil) {
    //Our changes have now been saved to the server.
  }
  else {
    //Trying to save to the server failed.
    //The category is now marked dirty indicating that it is not in sync with the server data.
  }
  }];
```

### Delete a category
```objectivec
[category deleteCategoryWithConnectedRules:@(YES) moveTransactionsToNewCategoryId:@(234) completion:^(NSError *_Nullable error){
  if (error == nil){
    //Our category has now been deleted from the server. All rules connected to this category have been deleted. All transactions mapped to this category have been mapped to a new category.
    //The category is now marked deleted and you should deallocate it. Any further api operations on this category are not allowed.
  }
  else {
    //Trying to delete from the server failed.
    //The category still exists in the server database and you can continue to work with it.
  }
  }];
```

### Refresh a category
```objectivec
[category refreshWithCompletion:^(NSError *_Nullable error){
  if (error == nil){
    //Our category now has the most up to date data from the server.
  }
  else {
    //Trying to refresh failed. Our category has not changed but we do not know if it has the most recent data.
  }
  }];
```
## MNFMerchant
MNFMerchant provides more detailed information on a particular merchant. Merchants can only be fetched and only one at a time.

### Fetch a merchant
```objectivec
[MNFMerchant fetchWithId:@(123) completion:^(MNFMerchant *_Nullable merchant, NSError *_Nullable error){
  if(error == nil){
    NSLog(@"This is our merchant %@",merchant);
  }
  }];
```

## MNFUpcoming
MNFUpcoming provides information on upcoming transactions that are expected either created by the user or calculated by the Meniga system based on transaction history. Upcoming transactions can be a single event or part of a recurring pattern that repeats. This pattern is described by the MNFRecurringPattern class.

### Fetch a single upcoming transaction
```objectivec
[MNFUpcoming fetchUpcomingWithId:@(999) completion:^(MNFUpcoming *upcoming, NSError *error){
  if(error == nil) {
    NSLog(@"This is our upcoming %@",upcoming);
  }
}];
```

### Fetch a list of upcoming transactions
```objectivec
NSDate *startDate = [NSDate dateWithTimeIntervalSinceNow:-100*24*60*60]; //Date a 100 days since now
NSDate *endDate = [NSDate date];
[MNFUpcoming fetchUpcomingFromDate:startDate toDate:endDate completion:^(NSArray<MNFUpcoming *> * _Nullable upcomings, NSError * _Nullable error) {
  if(error == nil){
    NSLog(@"This is our list of upcomings %@",upcomings);
  }
}];
```

### Fetch a filtered list of upcoming transactions
```objectivec
NSDate *startDate = [NSDate dateWithTimeIntervalSinceNow:-100*24*60*60]; //Date a 100 days since now
NSDate *endDate = [NSDate date];
[MNFUpcoming fetchUpcomingFromDate:startDate toDate:endDate accountIds:@"123,456" includeDetails:YES watchedOnly:NO recurringPatternId:@(71) paymentStatus:MNFUpcomingPaymentStatusOpen completion:^(NSArray<MNFUpcoming *> * _Nullable upcomings, NSError * _Nullable error){
  if(error == nil){
    NSLog(@"This is our filtered list of upcomings %@",upcomings);
  }
}];
```

### Create an upcoming transaction
```objectivec
[MNFUpcoming createUpcomingWithText:@"Text" amountInCurrency:@(100) currencyCode:@"GBP" date:[NSDate date] accountId:@(123) categoryId:@(456) isFlagged:nil isWatched:nil recurringPattern:nil completion:^(NSArray<MNFUpcoming *> * _Nullable upcomings, NSError * _Nullable error){
  if(error == nil){
    NSLog(@"We did not include a recurring pattern so this is our upcoming transaction %@",[upcomings firstObject]);
  }
}];
```

### Delete upcoming
```objectivec
[upcoming deleteUpcomingWithCompletion:^(NSError *error){
  if (error == nil){
    //Our upcoming transaction has now been deleted from the server.
    //The upcoming transaction is now marked deleted and you should deallocate it. Any further api operations on this category are not allowed.
  }
  else {
    //Trying to delete from the server failed.
    //The upcoming transaction still exists in the server database and you can continue to work with it.
  }
}];
```

### Save upcoming
```objectivec
upcoming.text = @"new text";
[upcoming saveAllInSeries:YES withCompletion:^(NSError *error){
  if(error == nil){
    //Changes we made to our upcoming transaction have been saved to the server.
    //Because we set saveAllInSeries as YES we have saved this change to all upcoming transactions that share the same recurring pattern as this one.
  }
}];
```

### Creating a recurring pattern
```objectivec
MNFUpcomingPattern *pattern = [[MNFUpcomingPattern alloc] init]; //First we create a pattern that models the cron job we need for scheduling.
pattern.dayOfMonth = @"1";
pattern.dayOfMonthInterval = @2;
//Here we have a pattern that repeats every other day, starting on the first day of every month.

MNFUpcomingRecurringPattern *repeat = [[MNFUpcomingRecurringPattern alloc] init]; //Next we create our recurring pattern.
repeat.pattern = pattern //This is the cron model we created earlier.
repeat.endDate = [NSDate dateWithTimeIntervalSinceNow:300*24*60*60]; //This pattern will end after 300 days.
//We don't need to set any other parameters, they will be automatically filled out when we use this pattern to create an upcoming transaction.

[MNFUpcoming createUpcomingWithText:@"Text" amountInCurrency:@(100) currencyCode:@"GBP" date:[NSDate date] accountId:@(123) categoryId:@(456) isFlagged:nil isWatched:nil recurringPattern:repeat completion:^(NSArray<MNFUpcoming *> * _Nullable upcomings, NSError * _Nullable error){
  if(error == nil){
    NSLog(@"This is a list of all the upcoming transactions created using the repeat pattern we created %@",upcomings);
  }
}];
```

## MNFUser
To get all the information on a user currently logged in we can us the MNFUser object. The MNFUser class exposes several api operations on a user. A user can be fetched, updated, deleted and refreshed. In addition a user can be reset, he can opt in and out of the Meniga system and additional metadata can be set.

### Fetch users
```objectivec
[MNFUser fetchUsersWithCompletion:(NSArray <MNFUser *> *_Nullable users, NSError *_Nullable error){
  if(error == nil){
    NSLog(@"These are our users %@",users);
  }
  }];
```

### Save a user
```objectivec
user.firstName = @"changed first name";
[user saveWithCompletion:^(NSError *_Nullable error){
  if (error == nil) {
    //Our changes have now been saved to the server.
  }
  else {
    //Trying to save to the server failed.
    //The user is now marked dirty indicating that it is not in sync with the server data.
  }
  }];
```

### Delete a user
```objectivec
[user deleteUserWithCompletion:^(NSError *_Nullable error){
  if (error == nil){
    //Our user has now been deleted from the server.
    //The user is now marked deleted and you should deallocate it. Any further api operations on this user are not allowed.
  }
  else {
    //Trying to delete from the server failed.
    //The user still exists in the server database and you can continue to work with it.
  }
  }];
```

### Refresh a user
```objectivec
[user refreshWithCompletion:^(NSError *_Nullable error){
  if (error == nil){
    //Our user now has the most up to date data from the server.
  }
  else {
    //Trying to refresh failed. Our user has not changed but we do not know if it has the most recent data.
  }
  }];
```

### Change culture
```objectivec
[user changeCulture:@"IS" withCompletion:(NSError *_Nullable error){
  if (error == nil){
    //Our culture has been changed.
  }
  else {
    //Our culture change failed.
  }
  }];
```

### Opt in
```objectivec
[user optInWithCompletion:(NSError *_Nullable error){
  if (error == nil){
    //The user is now in the Meniga system.
  }
  else {
    //Opt in failed.
  }
  }]
```

### Opt out
```objectivec
[user optOutWithCompletion:(NSError *_Nullable error){
  if (error == nil){
    //The user is now out of the Meniga system.
  }
  else {
    //Opt out failed.
  }
  }]
```

### Reset
```objectivec
[user resetWithCompletion:(NSError *_Nullable error){
  if (error == nil){
    //The user is now reset to its original setting.
  }
  else {
    //Reset failed.
  }
  }];
```

## MNFUserProfile
A user's profile can be obtained with MNFUserProfile.

### Fetch user profile
```objectivec
[MNFUserProfile fetchWithCompletion:(MNFUserProfile *_Nullable userProfile, NSError *_Nullable error){
  if (error == nil) {
    NSLog(@"This is our user profile %@",userProfile);
  }
  }];
```

### Save user profile
```objectivec
userProfile.numberOfCars = @2;
[userProfile saveWithCompletion:(NSError *_Nullable error){
  if (error == nil) {
    //Our changes have been saved to the server.
  }
  else {
    //Trying to save to the server failed.
    //The user profile is now marked dirty indicating that it is not in sync with the server data.
  }
  }];
```

## MNFSynchronization
In order to use the Meniga Service effectively it has to be synced periodically to the data realm in order to provide the most recent and accurate data. This is done through the MNFSynchronization class. Starting a synchronization will return a synchronization object with information on the progress of the synchronization session.

### Start synchronization
```objectivec
[MNFSynchronization startSynchronizationWithWaitTime:@1000 completion:(MNFSynchronization *_Nullable synchronization, NSError *_Nullable error) {
  if (error == nil) {
    NSLog(@"Synchronization was started, this is our synchronization object %@",synchronization);
  }
  }];
```

### Refresh synchronization
```objectivec
[synchronization refreshWithCompletion:(NSError *_Nullable error){
  if (error == nil) {
    //We now have the most recent information on this synchronization session.
  }
  }];
```

### Fetch current synchronization status
```objectivec
[MNFSynchronization fetchCurrentSynchronizationStatusWithCompletion:(MNFSynchronization *_Nullable synchronization, NSError *_Nullable error) {
  if (error == nil) {
    NSLog(@"This is the current synchronization status %@",synchronization);
  }
  }];
```

### Check if synchronization is needed
In order to find out if synchronization is needed it is best to fetch the current synchronization status. You can then query that synchronization object to check if synchronization is needed.
```objectivec
if ([synchronization isSynchronizationNeeded]) {
  //Synchronization is needed. Maybe you should start another synchronization session.
}
else {
  //Synchronization is not needed or cannot be determined from this object.
}
```

### Start synchronization and wait for completion
In order to conveniently handle synchronization in an asynchronous manner we provide an option of starting a synchronization session and passing a completion block that fires only when the synchronization either times out in the background or finishes. You provide the method with the total time out in milliseconds and an interval in milliseconds for how often the method should query the background for the status of the synchronization session.
```objectivec
Here we start a synchronization session with a 5 second time out and a 1 second interval.
[MNFSynchronization synchronizeWithTimeout:@5000 interval:@1000 completion:^(NSError *error) {

}];
```

## MNFAPIRequest
MNFAPIRequest provides the ability to call the API and bypass the model object layer. This is especially convenient when custom extensions have been made to the Meniga Services specific to a clients realm.

###Perform a URL request
```objectivec
[MNFAPIRequest requestWithAPIPath:@"path-without-base-URL" pathQuery:aQueryDictionary jsonBody:aSerializedJSONObject HTTPMethod:@"GET/POST/PUT/DELETE" completion:^(MNFResponse * _Nullable response) {
  if(response.error == nil){
    NSLog(@"Request was successful. Response data is: %@", response.result);
  }
}];
```

## MNFChallenge
MNFChallenge represents a challenge made to the user. All challenges are represented by an MNFChallenge object. Where the challenges differ in their description is captured in a property called challengeModel. This property which is of type id is deserialized using different model objects depending on the challenge type property.

### Fetch challenges
```objectivec
[MNFChallenge fetchChallengesWithIncludeExpired:nil excludeSuggested:nil excludeAccepted:nil completion:^(NSArray<MNFChallenge *> * _Nullable challenges, NSError * _Nullable error) {
        if (error == nil) {
          NSLog(@"These are our challenges: %@",challenges);
          MNFChallenge *challenge = [challenges firstObject];
          if([challenge.type isEqualToString:@"SuggestedSpending"]) {
            MNFSpendingChallenge *spendingChallenge = (MNFSpendingChallenge*)challenge.challengeModel;
            NSLog(@"This is a suggested spending challenge: %@",spendingChallenge);
          }
        }
    }];
```

### Accept a challenge
```objectivec
[challenge acceptChallengeWithTargetAmount:nil completion:^(NSError * _Nullable error) {
        if(error == nil) {
          //We have now accepted this challenge.
          //Our spending in this challenge is now tracked and our challenge updated with new information when we sync.
        }
    }];
```

### Create a challenge
```objectivec
//Let's create a challenge with custom properties that starts now and ends after 30 days.
[MNFChallenge challengeWithTitle:@"My title" description:@"My description" startDate:[NSDate date] endDate:[NSDate dateWithIntervalSinceNow:30*24*60*60] iconUrl:@"MyIconUrl" typeData:@{@"myTypeDataKey":@"myTypeDataValue"} completion:^(MNFChallenge * _Nullable challenge, NSError * _Nullable error) {
        if(error == nil) {
          NSLog(@"This is our newly created custom challenge: %@",challenge);
          MNFCustomChallenge *customChallenge = (MNFCustomChallenge*)challenge.challengeModel;
          //Our custom challenge metadata that we used to create the challenge is represented in this object.
          //Our custom challenge is not automatically accepted. We must accept it to participate.
        }
    }];
```

### Save a challenge
```objectivec
//You can only change certain properties for different types of challenges. Please refer to the API documentation for details.
//Let's change the title of our challenge (assuming this is a custom challenge).
challenge.title = @"My new title";
[challenge saveWithCompletion:^(NSError * _Nullable error) {
        if(error==nil) {
          //Our new challenge title is now saved to the server.
        }
    }];
```

### Change target amount for challenge
```objectivec
//You can change the target amount for both custom challenges and challenges of type 'SuggestedSpending'.
MNFSpendingChallenge *spendingChallenge = (MNFSpendingChallenge*)challenge.challengeModel;
spendingChallenge.targetAmount = @1000;
[challenge saveWithCompletion:^(NSError * _Nullable error) {
        if(error==nil) {
          //Our new target amount is now saved to the server.
        }
    }];
```

### Delete a challenge
```objectivec
[challenge deleteWithCompletion:^(NSError * _Nullable error) {
        if(error == nil) {
          //Our challenge is now deleted from the server.
          //The challenge is now marked deleted and you should deallocate it. Any further api operations on this challenge are not allowed.
        }
    }];
```
