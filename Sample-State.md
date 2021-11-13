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
      11: {
        id: 11,
        authorId: 1,
        trailId: 22,
        starRating: 5,
        activityType: "via ferrata",
        activityDate: "12/19/2019",
        title: "Awesome Hike!",
        body: "I loved the hike. Well-paved routes",          
      },
      25: {
        id: 25,
        authorId: 10,
        trailId: 52,
        starRating: 5,
        activityType: "skiing",
        activityDate: "11/19/2021",
        title: "Snowy Paradise for skiing",
        body: "This was a great mountain to ski down",
      }
    },
    trailConditions: {
        1: {
           id: 1, 
           trailId: 52,
           reviewId: 25,
           tags: "Great!" 
        },
        2: {
           id: 2, 
           trailId: 52,
           reviewId: 25,
           tags: "Scramble Snow" 
        },
        3: {
           id: 3, 
           trailId: 11,
           reviewId: 1,
           tags: "Rocky" 
        },
        4: {
           id: 4, 
           trailId: 11,
           reviewId: 1,
           tags: "Great!" 
        }
     },
     trails: {
        11: {
           id: 11,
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
        12: {
           id: 12,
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
        2: {
           id: 2,
           parkName: "Yosemite National Park",
           city: "Yosemite Valley",
           stateRegion: "California",
           country: "United States",
           parkType: "national",
           acreage: 759,620,
           parkDescription: "With over 3.5 million yearly visitors from throughout the world, the iconic Yosemite National Park is known for 
           some of the most beautiful hikes and landscapes in the United States. There are over 800 miles of trails to explore through 
           Yosemite Valley, Tuolumne Meadows, and Wawona. Yosemite has so much to see including the sequoias, the flower filed meadows and 
           valleys left behind from the glaciers, the highest waterfall in the United States, and the spectacular Half Dome and El Capitan.

           Entrance Fees
           You can pay the entrance fee or purchase an annual or lifetime pass at any park entrance station. (You can also purchase these in 
           advance, if desired.) All park entrances (except Hetch Hetchy) are open 24 hours per day. If the entrance station is unstaffed when 
           you arrive, you can pay on the way out.

           Seven-day pass if entering via:
           Non-commercial car, pickup truck, RV, or van with 15 or fewer passenger seats
           $35 per vehicle (no per-person fee)

           Motorcycle
           $30 per motorcycle (no per-person fee)

           Foot, bicycle, horse, or non-commercial bus or van with more than 15 passenger seats
           $20 per person aged 16 or older

           Accessibility: The Interagency Access Pass for free or discounted admission for US Citizens or permanent residents with permanent 
           disabilities is accepted here. There are designated handicapped-accessible parking spots in the major parking lots. The Yosemite 
           Valley Visitor Center is mobility equipment and stroller accessible and has wheelchair accessible bathrooms and a bookstore. Most 
           of the films at the Yosemite Theatre include closed-captioning. A limited amount of manual rental wheelchairs and electric scooters 
           are available at Yosemite Lodge or Curry Village during the summer. Assistive listening devices are also available at the Yosemite 
           Valley Visitor Center for ranger-led programs. ASL interpreters may be available with advanced notice of at least two weeks (email 
           yose_deaf_services@nps.gov). 

           Temporary disabled parking placards are available at the park entrance stations or visitor centers for those who not have a state- 
           issued permit or do not have it with them. All shuttle buses in the park are wheelchair accessible and can fit chairs under 46 
           inches long and 24 inches wide. The YARTS bus service from Merced or Mariposa is equipped with lifts but advanced notice is 
           required (call 1‐877‐989‐2787 at least 48 hours before). OPDMDs such as Segways are allowed in the park only for those with a 
           mobility disability.

           Foodservice facilities in the park are wheelchair accessible except for partial-accessibility in the Tuolomne Meadows Lodge and 
           White Wolf Lodge (both of these have stairs). The Yosemite Lodge and Wawona Hotel have wheelchair-accessible rooms. The Yosemite 
           Valley, Wawona, and Hetch Hetchy areas have wheelchair-accessible picnic tables. There are three campgrounds with campsites that 
           are wheelchair accessible. Service animals must be on-leash throughout the park. Additional accessible trails and facilities 
           information can be found here: https://www.nps.gov/yose/planyourvisit/upload/access.pdf",
           contact: "209-372-0200",
           park_hours: "Monday - Sunday: All Day",
           longitude: 86.43985749,
           latitude: -36.49385798,          
        },
        2: {
           id: 2,
           parkName: "Zion National Park",
           city: "Zion",
           stateRegion: "Utah",
           country: "United States",
           parkType: "national",
           acreage: 146,597,
           parkDescription: "Zion National Park is a unique landscape with high cliffs, narrow gorges and a beautiful view. The park has many 
           famous walks. Angels Landing is an intense switchback trail with truly spectacular views from the top of the canyon. Another famous 
           hike is the unique Narrows "Trail", a very long hike through a river that lies between a steep gorge. Other notable trails include 
           the East Rim Trail to the park's highest point, the Slot Canyon Subway Trail, and the family-friendly but equally beautiful Kayenta 
           Trail. There's also the paved Emerald Pools Trail and the more challenging West Rim Trail for backpackers.

           Please note that some hikes in this park require a permit. Please inquire before your visit.

           The park is open to visitors around the clock. Please note, however, that not all areas including the entrance and the visitor 
           center are occupied or open. Please also note that roads, trails and other parks in the park are closed seasonally. Shuttle buses 
           do not run from late November to mid-February.

           Tickets:

           Private Vehicle: $ 35. Valid for 7 days.
           Allows private, non-commercial vehicles (15 passengers maximum) and all residents of Zion National Park, including the Zion Canyon 
           and Kolob Canyon areas.

           Motorcycle: $ 30. Valid for 7 days.
           Lets a non-commercial motorcycle enter Zion National Park, including the Zion Canyon and Kolob Canyon areas.

           Per person: USD 20. Valid for 7 days.
           Admits a person without a car to Zion National Park, including the Zion Canyon and Kolob Canyon areas. Usually used for cyclists, 
           hikers and pedestrians. Young people under the age of 15 have free admission.

           Non-commercial organized groups: Valid for 7 days.
           Organized groups like Boy Scouts, Rotary, clubs, youth groups, churches, conventions, etc. that do not qualify for an academic fee 
           waiver will be charged as follows:
           Non-commercial vehicles with a vehicle capacity of 15 or less.
           $ 20.00 per person Non-commercial vehicles with a capacity of 16 or more. The fees do not exceed the trading fee for a vehicle of 
           the same size. Young people under the age of 15 are free. Individuals or families with a valid annual or lifetime ticket can use 
           their ticket for entry per person. Passport and photo ID must be present upon entry.

           Accessibility: Accepts the Interagency Access Pass for free or discounted entry for U.S. citizens or permanent residents with 
           permanent disabilities. The Zion Canyon Visitor Center and Human History Museum are wheelchair accessible and have accessible 
           bathrooms and drinking fountains. Orientation films contain subtitles. All shuttle buses in the park are wheelchair accessible and 
           will fit on chairs less than 45 inches long and 25 inches wide. Most Ranger-led programs are accessible, and hearing aids are 
           available for these programs upon reservation. A special parking permit is available at the visitor center or at the information 
           desks of the museum for driving private vehicles in the gorge.

           The Zion Lodge in Zion Canyon has four wheelchair-accessible rooms and wheelchairs for hire. It also has a mobility device 
           accessible snack bar, auditorium, gift shop, bathrooms and dining room. The picnic area of the visitor center and the picnic area 
           of the grotto are mobility devices that are accessible with packed, flat surfaces and barrier-free bathrooms. The Watchman 
           Campground has seven campsites with individual mobility equipment and two group spaces for groups. The amphitheater there has 
           wheelchair-accessible seating in the top row and access to the beach near campsite B56. Service animals must be kept on a leash in 
           the entire park. You can find more information about barrier-free paths and facilities here: 
           https://www.nps.gov/zion/planyourvisit/accessibility.htm",
           contact: "435-772-3256",
           park_hours: "",
           longitude: 86.43985749,
           latitude: -36.49385798,          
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