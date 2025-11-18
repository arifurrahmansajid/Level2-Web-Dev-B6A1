### 2) keyof in TypeScript – 
keyof কীওয়ার্ডটি কোনো অবজেক্টের প্রপার্টিগুলোর নামকে টাইপ হিসেবে বের করে আনে।
ভাবো, এটা ঠিক যেনো কোনো সরকারের মন্ত্রণালয়ের নামগুলোর একটি তালিকা পাওয়ার মতো — তুমি শুধু সেই তালিকায় থাকা মন্ত্রণালয়গুলোতেই লোক নিয়োগ করতে পারবে। নতুন মন্ত্রণালয় বানিয়ে সেখানে কাউকে বসানো যাবে না।

উদাহরণ হিসেবে ধরো, রুমোম ভাইয়ের কর্মচারীদের নিয়ে একটি অবজেক্ট আছে:
```
type Team = {
  frontend: string;
  backend: string;
  devOps: string;
};
```

এখন যদি আমরা এমন একটি ফাংশন বানাতে চাই যে শুধু স্ট্যাকের সঠিক নামগুলোই গ্রহণ করবে, তাহলে আমরা keyof ব্যবহার করতে পারি:

```
function getTeamMember(team: Team, department: keyof Team): string {
  return team[department];
}
const myTeam: Team = {
  frontend: "Arif",
  backend: "Tamal",
  devOps: "Alin"
};
console.log(getTeamMember(myTeam, "backend")); // Output: Tamal
```

যদি আমরা “marketing” মতো কোনো কিছু ব্যবহার করতে চাই — TypeScript আমাদের থামিয়ে দেবে।
এটাই keyof এর শক্তি।


## 1) Interface vs Type in TypeScript:- 

আমি যখন প্রথম TypeScript শেখা শুরু করি, তখন interface আর type নিয়ে বেশ কনফিউজড ছিলাম। ভাবতাম — দুটোই যদি কোনো অবজেক্টের আকৃতি (shape) নির্ধারণ করতে সাহায্য করে, তাহলে পার্থক্যটাই বা কোথায়!!

অনেক পরে বুঝলাম—দুটো কাজ একইরকম মনে হলেও interface সাধারণত অবজেক্টের স্ট্রাকচার ডিফাইন করতে বেশি ব্যবহৃত হয়, আর type আরও flexible — union, primitive, function shape—সবই ধরতে পারে। কিন্তু সাধারণ object এর জন্য দুটোই ব্যবহার করা যায়।

ভাবো, মেজবা ভাই আমাদের Programming Hero প্ল্যাটফর্মের জন্য একটি student অবজেক্ট তৈরি করতে বললেন। আমরা চাইলে এটা interface দিয়েও করতে পারি, আবার type দিয়েও করতে পারি 

### Using Interface:

```ts
type StudentType = {
  name: string;   // From StudentType
  course: string; // From StudentType
};

// Extra information in a separate type
type ExtraInfo = {
  level: number;  // Additional property
};

// Combine both types using intersection (&)
type FinalStudentType = StudentType & ExtraInfo;

// Create an object using the combined type
const learner2: FinalStudentType = {
  name: "Arif",
  course: "Level 2",
  level: 2,
};
```

### Using Type:

```ts
type StudentType = {
  name: string;
  course: string;
};
