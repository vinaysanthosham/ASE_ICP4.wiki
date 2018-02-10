### Welcome to the ASE_ICP4 wiki!

Name: Vinay Santhosham

Class Id: 32

LabId: 7-2

Mail-id: vsvzw@mail.umkc.edu

Professor: Yug Yung Lee

This Inclass Assignment is to build an Android Application with login and translation of languages as activities.

**Source code snippets:**

1. Code for setting Username and Password to login

`public void login(View view)
 {
    b = (Button)findViewById(R.id.button);
    ed1 = (EditText)findViewById(R.id.editText);
    ed2 = (EditText)findViewById(R.id.editText2);
            if(ed1.getText().toString().equals("vinay") &&                    ed2.getText().toString().equals("password")) {
            Toast.makeText(getApplicationContext(),         "Redirecting...",Toast.LENGTH_SHORT).show();
                Intent redirect = new Intent(LoginApp.this, translateApp.class);
                startActivity(redirect);
            }else{
         Toast.makeText(getApplicationContext(), "Wrong Credentials",Toast.LENGTH_SHORT ).show();
            }
        }`

2. API used to translate from one Language to other.

` public void translateText(View view) {
        TextView sourceTextView = (TextView) findViewById(R.id.txt_Email);
        TextView srcLangTextView = (TextView) findViewById(R.id.editText4);
        TextView desLangTextView = (TextView) findViewById(R.id.editText3);
        sourceText = sourceTextView.getText().toString();
        srcLang = srcLangTextView.getText().toString();
        desLang = desLangTextView.getText().toString();
        String getURL = "https://translate.yandex.net/api/v1.5/tr.json/translate?" +             "key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." +          "c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + sourceText +"&" +
                "lang="+ srcLang +"-"+ desLang+"&[format=plain]&[options=1]&[callback=set]";//The API service URL
        final String response1 = "";`

**Application Screenshots:**

3. The following screenshot contains login Page with Username, Password as text fields and Login as button.

![](https://github.com/vinaysanthosham/ASE_ICP4/blob/master/Documentation/Login%20Page.png) 

4. The following screenshot contains Login Page when wrong credentials entered.

![](https://github.com/vinaysanthosham/ASE_ICP4/blob/master/Documentation/wrong%20credentials.png)

5. The following screenshot contains Translate Page which is redirected when correct credentials entered in Login Page.

![](https://github.com/vinaysanthosham/ASE_ICP4/blob/master/Documentation/Translate%20App%20Page.png)

6. The following page contains the output when English is selected as Source Language And Telugu is selected as Target Language

![](https://github.com/vinaysanthosham/ASE_ICP4/blob/master/Documentation/Translate%20Page%20with%20inputs.png)


Source Code for the above application : https://github.com/vinaysanthosham/ASE_ICP4/tree/master/Source

Reference : https://www.tutorialspoint.com/android/android_login_screen.htm