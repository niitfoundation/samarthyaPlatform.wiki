This is a sample JSON data generator template, which you can use to generate the sample data from site http://beta.json-generator.com/

`[`
  `{'repeat(100)':{`

        `"username": '',`
	`"password":"password@123",`
	`"profilePic":"",`
        `"centerCode": "NIIT",`
        `"createdBy": "Coordinator",`
        `"profession": '{{random("Front end developer", "Testing", "BPO", "Retail", "Logistics")}}',`
        `"personalInfo": {`
            `"name": '{{firstName()}}',`
            `"fname": "",`
            `"lname": "{{surname()}}",`
            `"dob": "Sat Mar 25 1995 21:15:33 GMT+0530 (IST)",`
           `"email":"",`
     	`"role":"candidate",`

            `"gender": "{{random('male', 'female')}}",`
            `"age": '{{integer(20, 40)}}',`
            `"altemail": '',`
            `"contact": {`
                `"I": '{{integer(1000000000, 9999999999)}}'`
            `},`
            `"married": '{{random(true,false)}}',`
            `"prefLang": '{{random("English", "French", "German")}}',`
        `"nativeLang": '{{random("Tamil", "Hindi", "Telugu", "kanada")}}',`
            `"lang": [{`
                `"name": '{{random("Tamil", "Hindi", "Telugu", "kanada")}}',`
                `"r": '{{random(true,false)}}',`
                `"w": '{{random(true,false)}}',`
                `"s": '{{random(true,false)}}'`
            `}],`
           `"address" : {`
			`"address1" : "",`
			`"address2" : "",`
			`"landmark" : "{{street()}}",`
			`"district" : "{{city()}}",`
			`"state" : " {{state()}}",`
			`"pincode" : "{{integer(100000, 700000)}}"`
		`},`
            `"identity": [{`
                `"idType":"Aadhaar",`
                `"value":"{{integer(100000000000, 999999999999)}}"`
            `},`
`{`
				`"idType" : "RegNumber",`
				`"value" : "{{integer(100000, 700000)}}"`
			`}`
`]`
        `},`
        `"qualifications": [{`
            `"location" : "{{city()}}",`
			`"affiliation" : '{{random("Anna university", "Periyar university", "IIT", "NIIT")}}',`
			`"institute" : "KSR",`
			`"result" : "{{integer(0, 100)}}",`
			`"batch" : "2016-01-12T18:30:00.000Z",`
			`"academictype" : '{{random("B.E", "B.Tech", "B.A", "B.Sc")}}',`
			`"subject" : '{{random("ECE", "EEE", "CSE", "Mech")}}',`
			`"name" : "College"`

        `}]																						,`
        `"skills": [{`
           	`"experience" : "{{integer(0, 15)}}",`
			`"expertise" : "Moderate",`
			`"name" : '{{random("Java", "C", "C++", ".NET", "Angular", "React", "Nodejs")}}'`
        `}],`
        `"projects": [{`
            `"duration" : {`
				`"start": "Sun Jan 15 2017 21:15:33 GMT+0530 (IST)",`
                `"end": "Sun Jan 15 2017 21:15:33 GMT+0530 (IST)"`
			`},`
			`"skills" : [`
				`'{{random("Java", "C", "C++", ".NET", "Angular", "React", "Nodejs")}}'`
			`],`
			`"jobRole" : '{{random("Lead", "Manager", "Project Engineer", "HR", "Product deliver manager ", "consultant", "marketing manager")}}',`
			`"location" : '{{random("Bangalore", "Goa", "DElhi", "Kochi", "salem", "Chennai", "Hyderabad")}}',`
			`"name" :'{{random("digi", "digital", "samarthya", "lucy", "ocygen", "samarth")}}'`

        `}],`
        `"experiences": [{`
            	`"duration" : {`
				
				`"start": "Sun Jan 15 2017 21:15:33 GMT+0530 (IST)",`
                `"end": "Sun Jan 15 2017 21:15:33 GMT+0530 (IST)"`
			`},`
			`"location" : '{{random("Bangalore", "Goa", "DElhi", "Kochi", "salem", "Chennai", "Hyderabad")}}',`
			`"jobRole" : '{{random("Lead", "Manager", "Project Engineer", "HR", "Product deliver manager ", "consultant", "marketing manager")}}',`
			`"designation" : '{{random("Lead", "Manager", "Project Engineer", "HR", "Product deliver manager ", "consultant", "marketing manager")}}',`
			`"workplace" : '{{random("wipro", "infosys", "Tcs", "ivtl", "IBM", "accenture", "ICICI")}}'`

        `}],`
        `"jobPreferences": {`
           	`"looking" : '{{random(true,false)}}',`
		`"jobRoles" : [`
			`{`
				`"expectedSal" : {`
					`"min" : 10000,`
					`"max" : 1000000`
				`},`
				`"skills" : [`
					`'{{random("Java", "C", "C++", ".NET", "Angular", "React", "Nodejs")}}'`
				`],`
				`"availablefrom" : "Sun Jan 15 2017 21:15:33 GMT+0530 (IST)",`
				`"locations" : [`
					`'{{random("Bangalore", "Goa", "DElhi", "Kochi", "salem", "Chennai", "Hyderabad")}}'`
				`],`
				`"engagement" : '{{random("Full TIme", "Part Time")}}',`
				`"name" : '{{random("Lead", "Manager", "Project Engineer", "HR", "Product deliver manager ", "consultant", "marketing manager")}}'`
			`}`
		`]`

           
        `},`
        `"showcase" : [ ],`
        `"summary":{`
	`"summaryText":"hiiii"`
`},`
    `"":function(tags){`
      `this.personalInfo.fname=this.personalInfo.name;`
      `this.username=(this.personalInfo.fname+this.personalInfo.lname+'@gmail.com').toLowerCase();`
    	`this.personalInfo.email=this.username;`
      `this.profilePic="assets/img/"+this.personalInfo.gender+".jpg";`
       `this.personalInfo.altemail=(this.personalInfo.lname+'77'+'@gmail.com').toLowerCase();`
    `}`

    
`}}]`