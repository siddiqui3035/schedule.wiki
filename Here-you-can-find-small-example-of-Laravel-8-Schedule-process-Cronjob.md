1. Create a laravel file and create a database.
2. Create authentication.
3. add last_login fiend in the user table.
4. run php artisan migrate.
5. check user database by php artisan tinker -> App\Models\User::all();
6. add last_login in user model fillable array.

7. add last_login save process on App\Http\Controller\Auth\AuthenticatedSessionController 

    public function store(LoginRequest $request)
        {
            $request->authenticate();

            $user = auth()->user();

            $user->last_login = Carbon::now();
            $user->save();

            $request->session()->regenerate();

            return redirect()->intended(RouteServiceProvider::HOME);
        }

8. Create an artisan command for scheduling 

    php artisan make:command EmailInactiveUsers 

9. add created command signature and descriptions.

    protected $signature = 'email:inactive-users';

    protected $description = 'Email Inactive Users';

10. add logic on handel() method.

    public function handle()
    {
        $limit = Carbon::now()->subDay(7);

        $inactive_users = User::where('last_login', '<', '2022-02-10 09:00:00')->get();

        foreach($inactive_users as $user)
        
        {
            $user->notify(new NotifyInactiveUser());
            $this->info('Email send to' .$user->email);
        }
        
        // $this->info($limit);
        // return 0;
    }
11. Now create a notification for email template

    php artisan make:notification NotifyInactiveUser

    now implement (implements ShouldQueue) on Notification class.

12. Go to App\Console\kernel.php file and register artisan command

    protected $commands =[

        EmailInactiveUsers::class,
    ];

13. Add schedule command on schedule function

    protected function schedule(Schedule $schedule)

    {
        $schedule->command('email:inactive-users')->hourlyAt(17);
    }

14. Now run the schedule to make it automatically.

    php artisan schedule:work

15. For show email send formation with the user email address.

    php artisan email:inactive-users

16. For show queue work.

    php artisan queue:work
