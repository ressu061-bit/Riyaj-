# Riyaj-
Money control or ensure or guarantee the integrity of the world so much for everyone and regular watching ad 5 and 10 to
https://github.com/ressu061-bit/Riyaj-.githttps://github.com/ressu061-bit/Riyaj-.gitimport 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Earning App',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: LoginPage(),
    );
  }
}

// -------- Login Page --------
class LoginPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Login")),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            ElevatedButton(
              child: Text("Login with Gmail"),
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (context) => HomePage()),
                );
              },
            ),
            ElevatedButton(
              child: Text("Login with Phone"),
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (context) => HomePage()),
                );
              },
            ),
          ],
        ),
      ),
    );
  }
}

// -------- Home Page --------
class HomePage extends StatefulWidget {
  @override
  _HomePageState createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  int coins = 0;

  void watchAd() {
    setState(() {
      coins += 10; // हर ad देखने पर 10 coins मिलेंगे
    });
  }

  void referFriend() {
    setState(() {
      coins += 50; // refer पर 50 coins
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Earning App")),
      body: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          Text("Your Coins: $coins", style: TextStyle(fontSize: 22)),
          SizedBox(height: 20),
          ElevatedButton(
            onPressed: watchAd,
            child: Text("Watch Ad (Earn 10 coins)"),
          ),
          ElevatedButton(
            onPressed: referFriend,
            child: Text("Refer a Friend (Earn 50 coins)"),
          ),
          ElevatedButton(
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(builder: (context) => WalletPage(coins: coins)),
              );
            },
            child: Text("Go to Wallet"),
          ),
        ],
      ),
    );
  }
}

// -------- Wallet Page --------
class WalletPage extends StatelessWidget {
  final int coins;
  WalletPage({required this.coins});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text("Wallet")),
      body: Center(
        child: Text("Your Balance: $coins coins", style: TextStyle(fontSize: 24)),
      ),
    );
  }
}
