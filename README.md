// ┌───────────────────────────────┐
// │   Human → Developer → App     │
// └───────────────────────────────┘

class Human {
  constructor(name="Unknown") {
    this.species = "Homo Sapiens";
    this.name = name;
    this.skills = ["breathing", "eating", "sleeping"];
  }
}

class Developer extends Human {
  constructor(name="Dev") {
    super(name);
    this.mood = "💻";
    this.skills.push("coding", "debugging", "googling");
  }

  greet() {
    return `Hi! I'm ${this.name}...${this.mood}`;
  }

  createApp(appName, platform="Android & iOS") {
    return new App(this.name, appName, platform);
  }
}

class App {
  constructor(dev, appName, platform) {
    this.appName = appName;
    this.platform = platform;
    this.developer = dev;
    this.users = Math.floor(Math.random()*1000);
  }

  launch() {
    return `🚀 ${this.appName} launched on ${this.platform} by ${this.developer}! Users: ${this.users}`;
  }
}

// ===========================
// Demo Time
// ===========================
const naz = new Developer("bijoyroy");
console.log(naz.greet());

const cryptoApp = naz.createApp("CryptoBull");
console.log(cryptoApp.launch());

// Output Example:
// Hi! I'm bijoyroy...💻
// 🚀 CryptoBull launched on Android & iOS by bijoyroy! Users: 742
