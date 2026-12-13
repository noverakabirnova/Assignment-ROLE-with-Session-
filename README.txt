ShopEase - Lab 09 (Login, Registration, Roles and Security)
=============================================================

FOLDER
  Database/Lab09_Setup.sql    -> SQL Server script (tables + sample users)
  ShopEase/                   -> main WinForms project (Login, Register, 3 dashboards)
  InjectionDemo/              -> small project for the SQL injection demo
  ShopEase_Lab09.sln          -> open this in Visual Studio 2019/2022

SETUP (database naam ager thekei Lab09_23_52748_2 set kora ache)
  1) SSMS-e Database/Lab09_Setup.sql open kore Execute (F5) koro.
  2) Visual Studio-te ShopEase_Lab09.sln open kore ShopEase project Set as Startup Project -> F5.
  3) Login screen-er "Test database connection" link diye connection check koro.
  Server name .\SQLEXPRESS na hole shudhu 2 ta App.config-e "Server=..." change koro
  (jemon (localdb)\MSSQLLocalDB ba . ).

SAMPLE USERS  (sobar password = 1234)
  admin   -> SuperAdmin   Active
  karim   -> ShopOwner    Active   (TechZone)
  nasrin  -> ShopOwner    Active   (BookHouse)
  rafi    -> Customer     Active
  sadia   -> Customer     Active
  tanvir  -> ShopOwner    PENDING  (login korte parbe na, admin approve korle parbe)

TASK -> WHERE
  1  Users table, UNIQUE, CHECK, hash   : Database/Lab09_Setup.sql
  2  Register form + validation         : Forms/RegisterForm*.cs, Data/UserRepository.cs (Register)
  3  Login, 3 attempts, Pending message : Forms/LoginForm.cs, Data/UserRepository.cs (Login)
  4  Abstract User, polymorphism        : Models/User.cs, Utils/Session.cs
  5  Super Admin screen + injection     : Forms/SuperAdminForm*.cs, InjectionDemo/

INJECTION DEMO: InjectionDemo project Startup kore run koro.
  Username = admin' --     Password = jekono kichu
  "Login (UNSAFE)" -> Logged in as Platform Owner (SuperAdmin)
  "Login (SAFE - parameters)" -> Login refused

DEMO SEQUENCE (instructor-er shamne)
  1. SSMS: SELECT * FROM Users  -> shudhu hash, real password nai
  2. Register: ekta bhul input (red icon), ekta Customer, ekta ShopOwner "mitu" (Pending hobe)
  3. mitu / tanvir login -> "waiting for Super Admin approval"; 3 bar vul password -> Login button disable
  4. admin login -> search, Role/Status filter, mitu select -> Approve (confirmation) -> mitu ekhon login korte pare
  5. karim -> ShopOwnerForm, rafi -> CustomerForm, Logout -> cleared login form
  6. InjectionDemo
