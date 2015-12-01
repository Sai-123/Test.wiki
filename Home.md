Welcome to the Test wiki!
 HttpClient client = new HttpClient();
 
            MyClass test1 = new MyClass();
            test1.tet = "sdfsdfg";
            var response = client.PostAsync("http://localhost:56763/web/api/home",
            new StringContent(JsonConvert.SerializeObject(request).ToString(),
            Encoding.UTF8, "application/json"))
           .Result;

            if (response.IsSuccessStatusCode)
            {
                dynamic content = JsonConvert.DeserializeObject(
                    response.Content.ReadAsStringAsync()
                    .Result);

                JObject jalbum = content;
                VehAvailRS.Envelope env = jalbum.ToObject<VehAvailRS.Envelope>();
             
            }
            else
            {
                dynamic content = JsonConvert.DeserializeObject(
                    response.Content.ReadAsStringAsync()
                    .Result);
                JObject jalbum = content;
                var test = jalbum.ToObject<MessageTest>();
                
                
            }
        }