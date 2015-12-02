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
 MakeReservationOTA_VehResRQ makeres =
                new MakeReservationOTA_VehResRQ()
                {

                    VehResRQCore = new MakeReservationOTA_VehResRQVehResRQCore()
                    {OptionChangeIndicator = true,

                        VehRentalCore = new VehicleRentalCoreType()
                        {

                            PickUpDateTime = Convert.ToDateTime("2016-01-18T13:14:50"),
                            PickUpLocation = new VehicleRentalCoreTypePickUpLocation[] { new VehicleRentalCoreTypePickUpLocation { LocationCode = "LAX" } },
                            ReturnDateTime = Convert.ToDateTime("2016-01-19T13:14:50"),
                            ReturnDateTimeSpecified = true,
                            PickUpDateTimeSpecified = true,
                            ReturnLocation = new VehicleRentalCoreTypeReturnLocation() { LocationCode = "LAX" },
                        },
                        Customer = new CustomerPrimaryAdditionalType()
                        {
                            Primary = new CustomerPrimaryAdditionalTypePrimary()
                            {
                                PersonName = new PersonNameType[] { new PersonNameType() { GivenName = new string[] { "Mathew" }, Surname = "Chods" } },
                                
                                Telephone = new CustomerTypeTelephone[]{new CustomerTypeTelephone{PhoneNumber = "111-222-3333"}
                              
                                }
                        }
                      }, 
                        VendorPref = new CompanyNamePrefType() { Code = "ZT" },
                     VehPref = new VehiclePrefType() { Code = "PCAR", CodeContext = "ACRISS" }
                    },
                    VehResRQInfo = new MakeReservationOTA_VehResRQVehResRQInfo() { Reference = new VehicleReservationRQAdditionalInfoTypeReference() { Type = "8", ID = "469546", ID_Context = "InetID" } }

                };
               

            makeres.Target = MakeReservationOTA_VehResRQTarget.Production;//GetRatesOTA_VehAvailRateRQTarget.Production;
            makeres.Version = (decimal)2.000;
            makeres.PrimaryLangID = "EN";
            makeres.TransactionIdentifier = "Book";
            makeres.SequenceNmbr = "51818";

            SourceType a = new SourceType();
            a.RequestorID = new SourceTypeRequestorID() { Type = "4", ID = "C6E0D83FFEC043A4" };

            SourceType[] test = new SourceType[] { a };

            makeres.POS = test;