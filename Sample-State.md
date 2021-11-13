```js
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Jane",
        lastName: "Doe",
        email: "trial_email@123.com",
        city: "Boulder",
        state: "Colorado",
      },
      2: {
        id: 2,
        firstName: "John",
        lastName: "Doe",
        email: "trial2_email@123.com",
        city: "San Francisco",
        state: "California",
      },
      3: {
        id: 3,
        firstName: "Bob",
        lastName: "Smith",
        email: "trial4_email@123.com",
        city: "Louisville",
        state: "Kentucky",
      }
    },
    reviews: {
      1: {
        id: 1,
        authorId: 1,
        trailId: 1,
        starRating: 5,
        activityType: "hike",
        activityDate: "12/19/2019",
        title: "Awesome Hike!",
        body: "I loved the hike. Well-paved routes",          
      },
      2: {
        id: 2,
        authorId: 2,
        trailId: 1,
        starRating: 5,
        activityType: "backpacking",
        activityDate: "11/19/2021",
        title: "Loved my experience on this trail",
        body: "This was a great mountain hike, a little rocky, though",
      }
    },
    trailConditions: {
        1: {
           id: 1, 
           trailId: 1,
           reviewId: 1,
           tags: "Great!" 
        },
        2: {
           id: 2, 
           trailId: 1,
           reviewId: 1,
           tags: "Rocky" 
        },
        3: {
           id: 3, 
           trailId: 1,
           reviewId: 2,
           tags: "Rocky" 
        }
     },
     trails: {
        1: {
           id: 1,
           trailName: "Angels Landing Trail",
           parkId: 1,
           difficulty: "hard",
           length: 4.4,
           elevationGain: 1604,
           routeType: "Out & Back",
           description: "The Angels Landing Trail is a strenuous route in Zion National Park with steep drop-offs and very narrow 
                         sections. The technical route and incredible views of Zion Canyon make this hike the most popular in Zion.

                         Start by parking at The Grotto Trailhead or taking the West Rim Shuttle to The Grotto shuttle stop. Begin by                          
                         crossing a bridge over the Virgin River. The first 2-miles of the West Rim Trail are a well-maintained paved 
                         trail. Most of the path is sunny, but Refrigerator Canyon offers shade and often a cool breeze.

                         Eventually, you’ll come to Walter's Wiggles, a set of 21 switchbacks that take their name from Walter Ruesch, 
                         Zion National Park’s first superintendent. The last half-mile (0.8 km) follows a steep and narrow ridge from 
                         Scout Lookout to Angels Landing itself, a fantastic observation point 1500 feet above Zion Canyon. Anchored 
                         support chains are attached along some sections of the sheer cliff to assist your way up and down the carved 
                         steps. You are rewarded with an excellent view of the main canyon at the top.

                         Avoid standing near the edge at all times and do not hike the trail when it is wet, storming, or high winds are 
                         present. If you are afraid of heights, this trail is not recommended. Give yourself plenty of time to hike this 
                         trail before dark if starting late in the day. Although this is a popular hike all year round, summer 
                         afternoons can get extremely hot so it is recommended to visit in the spring and fall.

                         The parking lot here fills up quickly so be sure to arrive early. The road to the trail is also closed 
                         periodically to limit the number of visitors.",
           tips: "If you are not afraid of heights, this trail is rather simple in summer, and even winter is somewhat mild in Zion. In 
                  early February the temperature can reach 60F in late afternoon. The snow should be melted rather quickly. Hiking boots 
                  are a must and additional traction is recommended. 

                 There are very few people hiking up in winter. The feeling of having the place all to yourself is the main reason to 
                 try this in the winter. Even if you are not afraid of heights, be prepared and act with caution.

                 Hike up will take 1.5-2 hours. Coming down is another 1 hour. There is no water along the road so you will need to 
                 bring your own.",
           longitude: -112.95142,
           latitude: 37.25976,          
        },
        2: {
           id: 2,
           trailName: "Zion Narrows Riverside Walk",
           parkId: 1,
           difficulty: "easy",
           length: 1.9,
           elevationGain: 193,
           routeType: "Out & Back",
           description: "The Zion Narrows Riverside Walk is a 1.9 mile heavily trafficked out and back trail located near Springdale, 
                         Utah that features a waterfall and is good for all skill levels. The trail is primarily used for hiking, 
                         walking, running, and nature trips and is best used from March until October.Planning a trip to Zion to hike 
                         
                         The Narrows should be on every outdoor enthusiast's bucket list. This route 
                         along the Riverside Walk Trail is a relatively easy and paved out and back located at the end of the Zion 
                         Canyon Scenic Drive. This route only includes the maintained trail. Those looking for a longer adventure can 
                         find the full Zion Narrows route that continues down the river past this trail's endpoint. There is water and a 
                         restroom at the trailhead. You’ll also have access to sandy areas near the end of the entrance to the Narrows 
                         where you can cool your feet in the refreshing waters.",
           tips: "Be careful on the rocks as they tend to be slippery.  
                  Water shoes are recommended if you are planning to venture further up the Narrows to prevent slipping and cutting your 
                  feet.  
                  Paved trail can be icy in winter.  
                  Be aware of the danger of entering the Narrows during thunderstorms or heavy rainstorms that in flash floods water 
                  rises rapidly and the quick and heavy flow can cause injury or death due to fast moving debris or being swept away and 
                  drowning.",    
           longitude: -112.94829,
           latitude: 37.293665,
         }          
       },
     parks: {
        1: {
           id: 1,
           parkName: "Zion National Park",
           city: "Springdale",
           stateRegion: "California",
           country: "United States",
           parkType: "national",
           acreage: 146,597,
           parkDescription: "Zion National Park is a unique landscape with high cliffs, narrow gorges and a beautiful view. The park has 
           many famous walks. Angels Landing is an intense switchback trail with truly spectacular views from the top of the canyon. 
           Another famous hike is the unique Narrows "Trail", a very long hike through a river that lies between a steep gorge. Other 
           notable trails include the East Rim Trail to the park's highest point, the Slot Canyon Subway Trail, and the family-friendly 
           but equally beautiful Kayenta Trail. There's also the paved Emerald Pools Trail and the more challenging West Rim Trail for 
           backpackers.

           Please note that some hikes in this park require a permit. Please inquire before your visit.

           Tickets:

           Private Vehicle: $ 35. Valid for 7 days.
           Allows private, non-commercial vehicles (15 passengers maximum) and all residents of Zion National Park, including the Zion 
           Canyon and Kolob Canyon areas.

           Motorcycle: $ 30. Valid for 7 days.
           Lets a non-commercial motorcycle enter Zion National Park, including the Zion Canyon and Kolob Canyon areas.

           Per person: USD 20. Valid for 7 days.
           Admits a person without a car to Zion National Park, including the Zion Canyon and Kolob Canyon areas. Usually used for 
           cyclists, hikers and pedestrians. Young people under the age of 15 have free admission.

           Accessibility: Accepts the Interagency Access Pass for free or discounted entry for U.S. citizens or permanent residents with 
           permanent disabilities. The Zion Canyon Visitor Center and Human History Museum are wheelchair accessible and have accessible 
           bathrooms and drinking fountains. Orientation films contain subtitles. All shuttle buses in the park are wheelchair 
           accessible and will fit on chairs less than 45 inches long and 25 inches wide. Most Ranger-led programs are accessible, and 
           hearing aids are available for these programs upon reservation. A special parking permit is available at the visitor center 
           or at the information desks of the museum for driving private vehicles in the gorge.
           Service animals must be kept on a leash in the entire park.",
           contact: "Zion National Park
                     Springdale, UT 84767-1099
                     Visitor Information 1-435-772-3256",
           park_hours: "Monday - Friday: All Day
                       Please note, however, that not all areas including the entrance and the visitor center are occupied or open. 
                       Please also note that roads, trails and other parks in the park are closed seasonally. Shuttle buses do not run 
                       from late November to mid-February.",
           longitude: -112.83612,
           latitude: 37.16124,          
        }
     },
    userTrailPreferences: {
      1: {
        id: 1,
        userId: 3,
        trailId: 2,
        completion: true,
        favorited: true,
      },
      2: {
        id: 2,
        userId: 2,
        trailId: 1,
        completion: false,
        favorited: true,
      },
    },
    trailPhotos: {
      1: {
        id: 1,
        userId: 1,
        trailId: 1,
        photo: "url_string",
        caption: "our fun hike!",
      },
      2: {
        id: 2,
        userId: 1,
        trailId: 2,
        photo: "url_string",
        caption: "a great day",
      }
    },
    trailFilterTags: {
      1: {
        id: 1,
        trailId: 2,
        tag: "river views",
        topic: "attractions",
      },
      1: {
        id: 1,
        trailId: 2,
        tag: "cave",
        topic: "attractions",
      },
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signUp: ["first and last name and email fields cannot be blank", "password length is too short"],
    review: ["please rate the trail", "please list your activity type", "please fill out your date of activity", "text field can't be 
            blank" ],
    trailPhoto: ["please upload your photo" ]
  },
  session: { currentUserId: 25 }
}