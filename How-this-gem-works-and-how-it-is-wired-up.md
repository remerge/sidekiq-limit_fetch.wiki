Under `lib/sidekiq/extensions` 2 sidekiq classes are reopened those are `Sidekiq::Manager` and `Sidekiq::Queue`.  
When sidekiq tries to pick the next job it calls the method `retrieve_work` from `lib/sidekiq/limit_fetch` which tries to get a lock using its queue name.
Once the job is completed `acknowledge` is called on class `unit_of_work` which releases the lock. 

The Monitor class takes care of removing invalid processes and locks for them. 
The Selector class is responsible for creating locks on redis using lua and to keep uuid for a thread.
