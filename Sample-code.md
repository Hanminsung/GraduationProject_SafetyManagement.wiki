Safety manager part. It waits for a response from the server through a thread, and when the response arrives, it creates a list of objects that are already created and then displays it in the view.
<pre><code>@Override
        protected Void doInBackground(Void... unused) {
            Response.Listener<String> responseListener = new Response.Listener<String>() {
                @Override
                public void onResponse(String response) {
                    try{
                        JSONObject jsonResponse = new JSONObject(response);
                        //jsonObject 파싱 우리가 만들었던 오브젝트 response
                        JSONArray jsonArray = jsonResponse.getJSONArray("response");
                        //사용자 관리위한 수
                        int count = 0;
                        String userID, userPassword, userName, companyName, helmetOn, beltOn, shoesOn;
                        while(count < jsonArray.length())
                        {
                            JSONObject object = jsonArray.getJSONObject(count);
                            userID = object.getString("userID");
                            userPassword = object.getString("userPassword");
                            userName = object.getString("userName");
                            companyName = object.getString("companyName");
                            helmetOn = object.getString("helmetOn");
                            beltOn = object.getString("beltOn");
                            shoesOn = object.getString("shoesOn");

                            User user = new User(userID, userPassword, userName, companyName, helmetOn, beltOn, shoesOn);
                            if(!userID.equals("admin"))
                            {
                                userList.add(user);
                                saveList.add(user);
                            }
                            count++;
                        }

                    }catch(Exception e){
                        e.printStackTrace();
                    }
                }
            };

            UserListRequest userListRequest = new UserListRequest(responseListener);
            //Volley 이용해서 인터넷으로 보냄.
            RequestQueue queue = Volley.newRequestQueue(M_UserManagementActivity.this);
            queue.add(userListRequest);
            return(null);
        }</code></pre>

<br><br>

The next part is to change the view of the worker when the equipment is changed or not and send the data to the server.
<pre><code>@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_equipment_state);
        Intent intent = getIntent();

        final String userID = intent.getStringExtra("userID");

        final TextView titleTextView = (TextView) findViewById(R.id.titleTextView);
        final ImageView equipment1 = (ImageView) findViewById(R.id.equipment1);
        final ImageView equipment2 = (ImageView) findViewById(R.id.equipment2);
        final ImageView equipment3 = (ImageView) findViewById(R.id.equipment3);

        /*
        helmetCheck = Integer.parseInt(intent.getStringExtra("helmetID"));
        beltCheck = Integer.parseInt(intent.getStringExtra("beltID"));
        shoesCheck = Integer.parseInt(intent.getStringExtra("shoesID"));
        */
        String helmet = intent.getStringExtra("helmetID");
        String belt = intent.getStringExtra("beltID");
        String shoes = intent.getStringExtra("shoesID");

        helmetCheck = Integer.parseInt(helmet);
        beltCheck = Integer.parseInt(belt);
        shoesCheck = Integer.parseInt(shoes);

        beaconManager = new BeaconManager(this);
        // add this below:
        beaconManager.setRangingListener(new BeaconManager.RangingListener() {
            @Override
            public void onBeaconsDiscovered(Region region, List<Beacon> list) {
                helmetCount++;
                beltCount++;
                shoesCount++;

                if(!list.isEmpty()){
                    for(Beacon beacon : list){
                        if(beacon.getMinor() == helmetCheck)
                            helmetCount = 0;
                        if(beacon.getMinor() == beltCheck)
                            beltCount = 0;
                        if(beacon.getMinor() == shoesCheck)
                            shoesCount = 0;
                    }
                    /*
                    Beacon nearestBeacon = list.get(0);
                    Log.d("Airport", "Nearest Places: " + nearestBeacon.getRssi());
                    helmet.setText(nearestBeacon.getMinor() + "");
                    */
                    tempH = helmetStateCheck;
                    tempB = beltStateCheck;
                    tempS = shoesStateCheck;

                    if(helmetCount <= 1){
                        equipment1.setBackgroundResource(R.drawable.possible);
                        helmetStateCheck = "O";
                    }else{
                        equipment1.setBackgroundResource(R.drawable.impossible);
                        helmetStateCheck = "X";
                    }
                    if(beltCount <= 1){
                        equipment2.setBackgroundResource(R.drawable.possible);
                        beltStateCheck = "O";
                    }else{
                        equipment2.setBackgroundResource(R.drawable.impossible);
                        beltStateCheck = "X";
                    }
                    if(shoesCount <= 1){
                        equipment3.setBackgroundResource(R.drawable.possible);
                        shoesStateCheck = "O";
                    }else{
                        equipment3.setBackgroundResource(R.drawable.impossible);
                        shoesStateCheck = "X";
                    }

                    if((!helmetStateCheck.equals(tempH))||(!beltStateCheck.equals(tempB))||(!shoesStateCheck.equals(tempS))){
                        Response.Listener<String> responseListener = new Response.Listener<String>(){
                            @Override
                            public void onResponse(String response){

                                try{
                                    JSONObject jsonResponse = new JSONObject(response);
                                    boolean success = jsonResponse.getBoolean("success");
                                    if(success){
                                        AlertDialog.Builder builder = new AlertDialog.Builder(W_EquipmentStateActivity.this);
                                        builder.setMessage("안전장비 착용상태 변화감지").create().show();
                                    }
                                }catch(Exception e){
                                    e.printStackTrace();
                                }

                            }
                        };
                        EquipStateRequest equipRequest = new EquipStateRequest(userID, helmetStateCheck, beltStateCheck, shoesStateCheck, responseListener);
                        //Volley 이용해서 인터넷으로 보냄.
                        RequestQueue queue = Volley.newRequestQueue(W_EquipmentStateActivity.this);
                        queue.add(equipRequest);
                    }

                }
            }
        });

        region = new Region("ranged region", UUID.fromString("74278BDA-B644-4520-8F0C-720EAF059935"), null, null);
        //ibeacon UUID
        // 본인이 연결할 Beacon의 ID와 Major / Minor Code를 알아야 한다.

    }</code></pre>