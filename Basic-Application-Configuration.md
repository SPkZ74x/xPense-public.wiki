These config are for dedicated hosting only. **xPense public beta users do not need to config the system to work for them.**

This are the sample (default) config file:
<pre>
        public $CFG_Condition = null;


        public $APP_ID = "xPense";
	public $DB_HOST = "127.0.0.1";
	public $DB_USER = "root";
	public $DB_PASS = "";
	public $DB_PASS_2 = "";
	public $DB_PORT = 3306;
	public $DB_NAME = "SPKZ";
	public $Template_ErrorPage_Generic = "templates/Generic_Error.tpl";
	public $Template_ErrorPage_JSON = "templates/JSON_Error.tpl";
	public $Template_Page_Generic = "templates/Generic_Page.tpl";
	public $Template_PageFooter_Generic = "templates/Generic_Footer.tpl";
	public $Steam_APIKey = "XXXXXXXXXXXXXXXXX";
	public $AES_EncryptionKey = "01234567890123456789012";
        
	public $SYS_ALLOW_REGISTRATION = false;
	public $SYS_REG_ENABLE_CAPTCHA = false;
	public $SYS_REG_CAPTCHA_SITE_KEY = "xxx";
	public $SYS_REG_CAPTCHA_SECRET = "";
	public $SYS_REG_LIMIT_PER_EMAIL = 1;
	public $SYS_REG_DEFAULT_GROUP_ID = 1;
	
        public $SYS_PAYMENT_ALLOW_UPGRADE = false;
	public $TMPay_MerchID = "TEST";
	public $TMPay_ReturnURL = "http://";
        public $PAYPAL_MERCH_ID = null;
</pre>

Config Explanations will come soon.