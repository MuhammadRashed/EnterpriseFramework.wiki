Welcome to the EnterpriseFramework wiki!

You can build your app with three projects : Core - Data - Web
The Core project contains your models for example this class:

namespace Accounting.Core
{
    public class Account: BaseModel 
    {
        public string Code { get; set; }
        [Required]
        public string Name { get; set; }
        public bool IsParent { get; set; }
    }
}

in the Data project we can add the following : OurDbContext , OurFakeContext , OurUnitOfWork , Our Custom Repository.


    public class AccountingDbContext  : BaseDbContext , IDbContext
    {
        public AccountingDbContext()
        {
            Database.SetInitializer<AccountingDbContext>
               (new DropCreateDatabaseIfModelChanges<AccountingDbContext>());
        }
        DbSet<Account> Accounts { get; set; }
        DbSet<Journal> Journals { get; set; }
        DbSet<JournalAccount> JournalAccounts { get; set; }
    }

    public class AccountingFakeContext : FakeDbContext<AccountingFakeContext >, IDbContext
    {
        FakeDbSet<Account> Accounts { get; set; }
        FakeDbSet<Journal> Journals { get; set; }
        FakeDbSet<JournalAccount> JournalAccounts { get; set; }
    }

///Now with standard repositories


    public class AccountingUnitOfWork<TContext> : BaseUow<TContext>
        where TContext : IDbContext
    {
        public IDataRepository<Account> Accounts { get { return GetStandardRepository<Account>(); } }
        public IDataRepository<Journal> Journals { get { return GetStandardRepository<Journal>(); } }
        public IDataRepository<JournalAccount> JournalAccounts { get{ return GetStandardRepository<JournalAccount>(); } }
    }

Now in the Web project we can add controller like the following


    public class AccountController : BaseMasterController<Account 
                , AccountingUnitOfWork<AccountingDbContext>, AccountController >
    {
        public AccountController() : base (new AccountingUnitOfWork<AccountingDbContext>())
        {
            GetRepository = uow => uow.Accounts;
            IndexViewName = "IndexName";
            Title = "Account Management";
        }
    }

 
Now you have a full functional Insert / Update / Delete / List functions , but please note that you might need to create custom index in your view folder to customize the grid columns.

Enjoy!
والحمدلله رب العالمين