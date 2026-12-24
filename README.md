import 'dart:async';
import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class Question {
  const Question(this.text, this.options, this.answer);
  final String text;
  final List<String> options;
  final int answer; // position of the right option, starting at 0
}

const categories = <String, List<Question>>{
  'Science': [
    Question('Which planet is called the Red Planet?',
        ['Venus', 'Mars', 'Jupiter'], 1),
    Question('What gas do plants take in?',
        ['Oxygen', 'Nitrogen', 'Carbon dioxide'], 2),
    Question('What is H2O?', ['Water', 'Salt', 'Gold'], 0),
  ],
  'Geography': [
    Question('What is the capital of Iraq?',
        ['Basra', 'Baghdad', 'Erbil'], 1),
    Question('Which is the largest ocean?',
        ['Atlantic', 'Indian', 'Pacific'], 2),
    Question('Which country has Tokyo as its capital?',
        ['Japan', 'China', 'Korea'], 0),
  ],
  'Math': [
    Question('What is 7 × 8?', ['54', '56', '64'], 1),
    Question('What is half of 90?', ['40', '50', '45'], 2),
    Question('How many sides does a hexagon have?', ['6', '5', '8'], 0),
  ],
};

final highScores = <String, int>{};

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Quiz Game',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(colorSchemeSeed: Colors.deepPurple),
      home: const HomePage(),
    );
  }
}

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  void _open(BuildContext context, Widget page) {
    Navigator.push(context, MaterialPageRoute(builder: (_) => page));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Quiz Game'),
        actions: [
          IconButton(
            icon: const Icon(Icons.emoji_events),
            tooltip: 'High scores',
            onPressed: () => _open(context, const ScoresPage()),
          ),
        ],
      ),
      body: ListView(
        children: [
          for (final name in categories.keys)
            Card(
              margin: const EdgeInsets.all(8),
              child: ListTile(
                title: Text(name),
                trailing: const Icon(Icons.play_arrow),
                onTap: () => _open(context, QuizPage(category: name)),
              ),
            ),
        ],
      ),
    );
  }
}

class QuizPage extends StatefulWidget {
  const QuizPage({super.key, required this.category});
  final String category;

  @override
  State<QuizPage> createState() => _QuizPageState();
}

class _QuizPageState extends State<QuizPage> {
  late final List<Question> _questions =
      [...categories[widget.category]!]..shuffle();
  Timer? _timer;
  int _index = 0;
  int _score = 0;
  int _seconds = 15;
  int? _selected;
  bool _answered = false;

  @override
  void initState() {
    super.initState();
    _startTimer();
  }

  void _startTimer() {
    _timer?.cancel();
    _seconds = 15;
    _timer = Timer.periodic(const Duration(seconds: 1), (_) {
      setState(() => _seconds--);
      if (_seconds == 0) _answer(null);
    });
  }

  void _answer(int? choice) {
    if (_answered) return;
    _timer?.cancel();
    setState(() {
      _answered = true;
      _selected = choice;
      if (choice == _questions[_index].answer) _score++;
    });
  }

  void _next() {
    setState(() {
      _index++;
      _answered = false;
      _selected = null;
      if (_index < _questions.length) {
        _startTimer();
      } else if (_score > (highScores[widget.category] ?? 0)) {
        highScores[widget.category] = _score;
      }
    });
  }

  @override
  void dispose() {
    _timer?.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text(widget.category)),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: _index == _questions.length ? _result() : _question(),
      ),
    );
  }

  Widget _result() {
    return Center(
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Text('You scored $_score / ${_questions.length}',
              style: Theme.of(context).textTheme.headlineMedium),
          const SizedBox(height: 16),
          FilledButton(
            onPressed: () => Navigator.pop(context),
            child: const Text('Back to categories'),
          ),
        ],
      ),
    );
  }

  Widget _question() {
    final q = _questions[_index];
    return ListView(
      children: [
        Text('Question ${_index + 1} of ${_questions.length}'
            '   •   $_seconds s'),
        const SizedBox(height: 16),
        Text(q.text, style: Theme.of(context).textTheme.headlineSmall),
        const SizedBox(height: 16),
        for (var i = 0; i < q.options.length; i++)
          Card(
            color: !_answered
                ? null
                : i == q.answer
                    ? Colors.green.shade200
                    : i == _selected
                        ? Colors.red.shade200
                        : null,
            child: ListTile(
              title: Text(q.options[i]),
              onTap: _answered ? null : () => _answer(i),
            ),
          ),
        if (_answered)
          FilledButton(onPressed: _next, child: const Text('Next')),
      ],
    );
  }
}

class ScoresPage extends StatelessWidget {
  const ScoresPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('High scores')),
      body: ListView(
        children: [
          for (final name in categories.keys)
            ListTile(
              title: Text(name),
              trailing: Text('${highScores[name] ?? 0}'),
            ),
        ],
      ),
    );
  }
}
