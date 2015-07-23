
>The first week of the internship was all about familiarizing the framework that the site uses, in this case, Laravel 4.2. We were given tutorial and introduction in the framework. The first task that was given to us was to make a CRUD (Create-Read-Update-Delete) for a user entity. After creating the CRUD for the user, optimization of code was done like the proper naming of variables and new entities were added such as admin, book, and item controller. With the addition of the said entities, an improved code hence the use of the BaseController where all of the functions that are applicable to all controllers are placed. Validation and search functions for entities were also added aside from the CRUD. 

>	Once the whole simple system was developed, we were then introduced to using Git through PHP Eclipse. Second week was when our supervisor assigned us a task to develop a Daily Time Record (DTR) for the company employees. The designated task to me was the Facebook Log In. When I was finished with the task, the system where the whole company evolves was introduced to us. We installed the Stardibs website then I was again assigned in Facebook Log In for the second version of the site. The last task that was given to me was the email sending of the verification and referral done by a user.

>    Here's the summary of tasks per week:

>    **First Week**
+ Tutorial and Introduction on Laravel Framework. Installation of Laravel for those who do not have one.
+ CRUD for User[entity]
+ CRUD with search and optimization of codes
+ Validation in Laravel
+ Introduction to Git using PHP Eclipse

>**Second Week**
+ Exploring Facebook Login SDK 
+ Facebook Log In for CRUD made on the first week
+ Introduction to DTR Project
+ Working on DTR (Facebook Log In)
+ Git Explore (Pull, clone, commit)

> **Third week**
+ DTR User Interface
+	DTR Project Presentation
+	Installing of Stardibs Website
+	Stardibs Dashboard Exploration
+	Addition of Facebook login in stardibs site

> **Fourth Week**
+ Email verification sending
+ Polishing details in registration 
+ Improving some functions that are not working for the registration
+ Team Bldg (Batangas)

> **Fifth Week**
+ Improvement in Additional Information page for Facebook Log In to make it look lighter
+ Incorporating Facebook Log In in all pages when not logged in and not just in the index page
+ Fixing referral stars and welcome bonus stars to users
+ Fixing referral email and email verification when clicked (Verified attribute of User must be changed)
+ Referral must not be changed when a person is referred
+ Making facebook name as the default value for username



***
**Code Snippets**

+ Creating User in CRUD
        
              `public function store()
	       {
		$message= 'created!';
		$validator = Validator::make(Input::all(), $this->insertRules);
		if ($validator->fails()) {
       	 	$messages = $validator->messages();
       	 	$validator->errors()->add('field', 'Something is wrong with this field');
        	return Redirect::to($this->createView)
            	->withErrors($validator);
                } else {
	        $mainModel= $this->mainModel;
		foreach($this->storeAttributes as $attributes)
		{
		$mainModel[$attributes]=Input::get($attributes);
		}
		$this->preSave($mainModel);
                if($mainModel->save()){
		$this->postSave($mainModel, $message);
		}
		return View::make($this->storeView);
		}		
	        }`

+ Facebook login	
    	
        `session_start();
    	$app_id='767537120031009';
    	$app_secret='b6bcd1316f969bda285b55575c1198d2';
    	$path = 'http://localhost:8000/';
    	$redirect_url= $path;

    	FacebookSession::setDefaultApplication($app_id, $app_secret);
    	$helper = new FacebookRedirectLoginHelper($redirect_url);
    	$session = $helper->getSessionFromRedirect();
  
 		if (isset($session)) {
    		$request= new FacebookRequest($session, 'GET', '/me');
    		$response= $request->execute();
    		$graph=$response->getGraphObject(GraphUser::classname());
			$fb=$graph->getId();
			$fb_name= $graph->getName();
			$fb_name= strtolower($fb_name);
			$fb_name= preg_replace('/\s+/','',$fb_name);

    		$user =  $this->registration->where('fb_id',$fb)->first();

			if($user)
			{
				Auth::loginUsingId($user->user_id);
				return Redirect::route('frontend.website.login');
			}
			else
			{
				return View::make('app.frontend.website.registration.registration-facebook')
    			->with('password', $fb)
				->with('username', $fb_name);
			}
  		}`
+ Sending Verification Email

                               `$token_url = URL::route('frontend.website.register.activate', $token);
				$additionalConfig = array();
				$additionalConfig['user']  	   = Input::all();

				$after_content = "To complete your registration, please click this link: <br /><br />";
				$after_content .= "<a href='".$token_url."'' target='_blank'>Activate my stardibs.com Account</a>";
				
				
				 $additionalConfig['recipient_email'] = Input::get('email');
				 $additionalConfig['recipient_name'] = ucwords(Input::get('first_name'));
				 $additionalConfig['after_content'] = $after_content;
						
				$this->emailTemplate->sendEmailTemplate('registration', $additionalConfig );`

***

> All of the modules assigned to me were finished before the deadline. A fully working facebook login for sample site, DTR, and for the latest version of Stardibs site was done. The Email sending for the verification of the account was also accomplished as well as adding additional points for the users in the form of Welcome Bonus Stars and Referral Commission Stars.
	
>The team has a daily code review session every five in the afternoon to give opinions and constructive criticism on how he/she can optimize the codes. It was really helpful because sometimes, the programmer can't see her own mistakes and the improvement that can be done to make the code work. But of course, the help of the supervisor had also been useful when the intern doesn't know what to do anymore. 
	
>One of the project assigned to the interns, the Daily Time Record (DTR), is now being used by the company employees. The next modules assigned to the interns are for the enhancement of the new version of Stardibs site that will be launched this coming August.
	
>Working in Stardibs has been a great experience for both fun and enhancing skill reasons. The modules they assigned to the interns proved that they treat their interns as a Junior Programmer and was given equal responsibility as if they are the company's employees. The company itself and the training they gave was really one of a kind.


