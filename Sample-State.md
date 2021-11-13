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
        activityType: "camping",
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
           reviewId: 2,
           tags: "Rocky" 
        }
     },
     trails: {
        1: {
           id: 1,
           trailName: "primitive path",
           parkId: 1,
           difficulty: "medium",
           length: 5,
           elevationGain: 2000,
           routeType: "Out-and-Back",
           description: "this is a heavily trafficked loop trail located near Pelham, 
           Alabama that features a waterfall and is rated as moderate. The trail is 
           primarily used for hiking, walking, and nature trips and is accessible 
           year-round. Dogs are also able to use this trail.",
           tips: "this trails can be hot, especially the climb back out at the end.  Bring plenty of water for the hike. There are 
           restrooms and water fountains near the parking lot.",
           longitude: 86.43985749,
           latitude: -36.49385798,          
        },
        2: {
           id: 2,
           trailName: "snowy mountain trail",
           parkId: 12,
           difficulty: "hard",
           length: 20,
           elevationGain: 5000,
           routeType: "Loop",
           description: "This trail is a 20 mile heavily trafficked 
           loop trail located near Yosemite Valley, California that features a 
           waterfall and is rated as difficult. The trail is primarily used for 
           hiking, camping, and backpacking and is best used from April until 
           October.",
           tips: "",    
           longitude: 36.43985749,
           latitude: -86.49385798,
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

           Service animals must be kept on a leash in the entire park. 
           You can find more information about barrier-free paths and facilities here: 
           https://www.nps.gov/zion/planyourvisit/accessibility.htm",
           contact: "435-772-3256",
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
        userId: 20,
        trailId: 10,
        completion: true,
        favorited: true,
      },
      2: {
        id: 2,
        userId: 30,
        trailId: 10,
        completion: false,
        favorited: true,
      },
    },
    trailPhotos: {
      1: {
        id: 1,
        userId: 20,
        trailId: 10,
        photo: "url_string",
        caption: "our fun hike!",
      },
      2: {
        id: 2,
        userId: 20,
        trailId: 20,
        photo: "url_string",
        caption: "a great day",
      }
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