```json
{
	"info": {
		"_postman_id": "08ef5dd8-4906-43fc-907e-0f4f33fba7e5",
		"name": "Foraneos-udg-API",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "Complaint Types",
			"item": [
				{
					"name": "getAll",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/complaintTypes?hash=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"complaintTypes"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Complaints",
			"item": [
				{
					"name": "getAll",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations/1/complaints?hash=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"complaints"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "post",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n\t\"userId\": 1,\n\t\"locationId\": 1,\n\t\"complaintTypeId\": 1,\n\t\"comment\": \"comment1\"\n}"
						},
						"url": {
							"raw": "{{domain}}/locations/1/complaints?hash=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"complaints"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "delete",
					"request": {
						"method": "DELETE",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations/1/complaints/2?hash=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"complaints",
								"2"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Email",
			"item": [
				{
					"name": "post",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n\t\"userId\": 1,\n\t\"email\": \"another@email.com\"\n}"
						},
						"url": {
							"raw": "{{domain}}/email?hash=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"email"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "delete",
					"request": {
						"method": "DELETE",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/email/1?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"email",
								"1"
							],
							"query": [
								{
									"key": "hash",
									"value": null
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Lives",
			"item": [
				{
					"name": "getAll",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations/1/lives?hash=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"lives"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "post",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"userId\": 28,\n  \"locationId\": 5, \n  \"startDate\": \"2005-5-5\",\n  \"endDate\": \"2006-5-5\"\n}"
						},
						"url": {
							"raw": "{{domain}}/locations/5/lives?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"5",
								"lives"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "put",
					"request": {
						"method": "PUT",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"active\": 1,\n  \"endDate\": \"2007-5-5\"\n}"
						},
						"url": {
							"raw": "{{domain}}/locations/5/lives/51?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"5",
								"lives",
								"51"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "patch",
					"request": {
						"method": "PATCH",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"endDate\": \"2008-5-5\"\n}"
						},
						"url": {
							"raw": "{{domain}}/locations/5/lives/28?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"5",
								"lives",
								"28"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Lives In",
			"item": [
				{
					"name": "getAll",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/users/1/livesIn?hash=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"users",
								"1",
								"livesIn"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Location Image",
			"item": [
				{
					"name": "post",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"locationId\": 1,\n  \"image\": \"newImage1\",\n  \"description\": \"newImageDescription\"\n}"
						},
						"url": {
							"raw": "{{domain}}/locationImage?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locationImage"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "delete",
					"request": {
						"method": "DELETE",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locationImage/101?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locationImage",
								"101"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Location Service",
			"item": [
				{
					"name": "post",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"locationId\": 1,\n  \"serviceId\": 10\n}"
						},
						"url": {
							"raw": "{{domain}}/locations/1/locationService?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"locationService"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "delete",
					"request": {
						"method": "DELETE",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations/1/locationService/10?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"locationService",
								"10"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Locations",
			"item": [
				{
					"name": "get",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations/1?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1"
							],
							"query": [
								{
									"key": "hash",
									"value": null
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "getAll",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations?orderBy=cost&orderSense=ASC&limitOffset=0&limitCount=10&hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations"
							],
							"query": [
								{
									"key": "orderBy",
									"value": "cost",
									"description": "Can be 'cost', 'avgRate', 'avgServicesRate', 'avgSecurityRate', 'avgLocalizationRate', 'avgCostBenefictRate'"
								},
								{
									"key": "orderSense",
									"value": "ASC",
									"description": "Can be 'ASC', 'DESC'"
								},
								{
									"key": "limitOffset",
									"value": "0",
									"description": "Number to start the count"
								},
								{
									"key": "limitCount",
									"value": "10",
									"description": "Number of elements"
								},
								{
									"key": "hash",
									"value": null
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "post",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"ownerUserId\": 4,\n  \"lattitude\": 11.11,\n  \"longitude\": 11.11,\n  \"street\": \"streetx\",\n  \"colony\": \"colonyx\",\n  \"postalCode\": 44512,\n  \"streetAcross1\": \"streetAcrossOne\",\n  \"streetAcross2\": \"streetAcrossTwo\",\n  \"extNum\": 1,\n  \"intNum\": 1,\n  \"numRooms\": 2,\n  \"description\": \"description1\",\n  \"restrictions\": \"restrictions1\",\n  \"cost\": 21.48\n}"
						},
						"url": {
							"raw": "{{domain}}/locations?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "put",
					"request": {
						"method": "PUT",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"postalCode\": 11111,\n  \"numRooms\": 4,\n  \"description\": \"another description\",\n  \"restrictions\": \"another restriction\",\n  \"cost\": 2000.00\n}"
						},
						"url": {
							"raw": "{{domain}}/locations/51?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"51"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "patch",
					"request": {
						"method": "PATCH",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"description\": \"another another description\"\n}"
						},
						"url": {
							"raw": "{{domain}}/locations/51?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"51"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "delete",
					"request": {
						"method": "DELETE",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations/51?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"51"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Rates",
			"item": [
				{
					"name": "post",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n\t\"userId\": 1,\n\t\"locationId\": 1,\n\t\"commentTitle\": \"commentTitle\",\n\t\"comment\": \"comment\",\n\t\"date\": \"2000-1-1\",\n\t\"servicesRate\": 5,\n\t\"securityRate\": 5,\n\t\"localizationRate\": 5,\n\t\"costBenefictRate\": 5\n}"
						},
						"url": {
							"raw": "{{domain}}/locations/1/rates?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"rates"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "get",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations/1/rates/1?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"rates",
								"1"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "getAll",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations/1/rates?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"rates"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "delete",
					"request": {
						"method": "DELETE",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations/1/rates/1?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"rates",
								"1"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Services",
			"item": [
				{
					"name": "getAll",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/services?hash=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"services"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Users",
			"item": [
				{
					"name": "get",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/users/1?hash=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"users",
								"1"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "getAll",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/users?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"users"
							],
							"query": [
								{
									"key": "hash",
									"value": null
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "post",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"userType\": 1,\n    \"username\": \"NewUsername\",\n    \"password\": \"Password1\",\n    \"name\": \"Foraneo\",\n    \"firstSurname\": \"fSurname\",\n    \"secondSurname\": \"sSurname\",\n    \"profileImage\": \"sSurname1\",\n    \"birthdate\": \"2001-1-5\",\n    \"gender\": 1,\n    \"mainEmail\": \"main@email.com\"\n}"
						},
						"url": {
							"raw": "{{domain}}/users?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"users"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "put",
					"request": {
						"method": "PUT",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"name\": \"Another Foraneo\"\n}"
						},
						"url": {
							"raw": "{{domain}}/users/51?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"users",
								"51"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "patch",
					"request": {
						"method": "PATCH",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n    \"name\": \"Don Foraneo\"\n}"
						},
						"url": {
							"raw": "{{domain}}/users/51?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"users",
								"51"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "delete",
					"request": {
						"method": "DELETE",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/users/3?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"users",
								"3"
							],
							"query": [
								{
									"key": "hash",
									"value": null
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Messages",
			"item": [
				{
					"name": "get",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations/1/messages/1?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"messages",
								"1"
							],
							"query": [
								{
									"key": "hash",
									"value": null
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "getAll",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/locations/1/messages?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"messages"
							],
							"query": [
								{
									"key": "hash",
									"value": null
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "post",
					"request": {
						"method": "POST",
						"header": [
							{
								"key": "Content-Type",
								"value": "application/json"
							}
						],
						"body": {
							"mode": "raw",
							"raw": "{\n  \"senderUserId\": 1,\n  \"locationId\": 1,\n  \"message\": \"message1\",\n  \"time\": \"2000-1-1 1:1:1\"\n}"
						},
						"url": {
							"raw": "{{domain}}/locations/1/messages?hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"locations",
								"1",
								"messages"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				}
			]
		},
		{
			"name": "Auth",
			"item": [
				{
					"name": "confirmEmail",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/auth/confirmEmail?hash=&emailId=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"auth",
								"confirmEmail"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								},
								{
									"key": "emailId",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "login",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/auth/login?username=Username1&password=PassWord1&hash",
							"host": [
								"{{domain}}"
							],
							"path": [
								"auth",
								"login"
							],
							"query": [
								{
									"key": "username",
									"value": "Username1"
								},
								{
									"key": "password",
									"value": "PassWord1"
								},
								{
									"key": "hash",
									"value": null
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "logout",
					"request": {
						"method": "DELETE",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/auth/logout?hash=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"auth",
								"logout"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "reqPassRecovery",
					"request": {
						"method": "GET",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/auth/reqPasswordRecovery?email=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"auth",
								"reqPasswordRecovery"
							],
							"query": [
								{
									"key": "email",
									"value": ""
								}
							]
						}
					},
					"response": []
				},
				{
					"name": "passRecovery",
					"request": {
						"method": "POST",
						"header": [],
						"body": {
							"mode": "raw",
							"raw": ""
						},
						"url": {
							"raw": "{{domain}}/auth/passwordRecovery?hash=&password=",
							"host": [
								"{{domain}}"
							],
							"path": [
								"auth",
								"passwordRecovery"
							],
							"query": [
								{
									"key": "hash",
									"value": ""
								},
								{
									"key": "password",
									"value": ""
								}
							]
						}
					},
					"response": []
				}
			]
		}
	],
	"event": [
		{
			"listen": "prerequest",
			"script": {
				"id": "9e935b47-29fb-48f9-b277-85fccecb7886",
				"type": "text/javascript",
				"exec": [
					""
				]
			}
		},
		{
			"listen": "test",
			"script": {
				"id": "3a3e4e1c-09a3-4b85-8bf2-a565362d378c",
				"type": "text/javascript",
				"exec": [
					""
				]
			}
		}
	]
}
```