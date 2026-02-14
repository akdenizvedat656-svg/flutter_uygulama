import 'package:flutter/material.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: const HizmetEkrani(),
      theme: ThemeData(primarySwatch: Colors.blue, useMaterial3: true),
    );
  }
}

class HizmetEkrani extends StatefulWidget {
  const HizmetEkrani({super.key});

  @override
  State<HizmetEkrani> createState() => _HizmetEkraniState();
}

class _HizmetEkraniState extends State<HizmetEkrani> {
  String seciliHizmet = "Tesisatçı";

  final List<Map<String, dynamic>> esnaflar = [
    {"ad": "Ahmet Usta", "fiyat": 450, "mesafe": 0.8, "tel": "0543 123 45 67"},
    {"ad": "Mehmet Abi", "fiyat": 380, "mesafe": 1.2, "tel": "0555 987 65 43"},
    {"ad": "Zeynep Teyze", "fiyat": 520, "mesafe": 0.4, "tel": "0532 111 22 33"},
    {"ad": "Veli Usta", "fiyat": 400, "mesafe": 2.1, "tel": "0544 444 55 66"},
  ];

  @override
  Widget build(BuildContext context) {
    // seçilen hizmete göre sıralı liste (sabit fiyatlar kullanıyoruz)
    final sirali = [...esnaflar]..sort((a, b) => a["fiyat"].compareTo(b["fiyat"]));

    return Scaffold(
      appBar: AppBar(
        title: const Text("Mahalle Hizmet"),
        centerTitle: true,
      ),
      body: Column(
        children: [
          // Hizmet seçimi
          Padding(
            padding: const EdgeInsets.all(12),
            child: SegmentedButton<String>(
              segments: const [
                ButtonSegment(value: "Tesisatçı", label: Text("Tesisat")),
                ButtonSegment(value: "Elektrikçi", label: Text("Elektrik")),
                ButtonSegment(value: "Boyacı", label: Text("Boya")),
              ],
              selected: {seciliHizmet},
              onSelectionChanged: (Set<String> secim) {
                setState(() => seciliHizmet = secim.first);
              },
            ),
          ),

          // Liste
          Expanded(
            child: ListView.builder(
              itemCount: sirali.length,
              itemBuilder: (context, i) {
                final e = sirali[i];
                final enUcuz = i == 0;
                return ListTile(
                  leading: CircleAvatar(
                    backgroundColor: enUcuz ? Colors.green : Colors.blueGrey,
                    child: Text("${i + 1}"),
                  ),
                  title: Text(e["ad"], style: const TextStyle(fontWeight: FontWeight.bold)),
                  subtitle: Text("\( {e["fiyat"]} ₺    •   \~ \){e["mesafe"]} km"),
                  trailing: enUcuz
                      ? const Chip(
                          label: Text("En Ucuz", style: TextStyle(color: Colors.white)),
                          backgroundColor: Colors.green,
                        )
                      : null,
                  onTap: () {
                    showDialog(
                      context: context,
                      builder: (_) => AlertDialog(
                        title: Text("${e["ad"]} ile iletişime geç"),
                        content: Text("Telefon: ${e["tel"]}\n\nMesaj göndermek ister misin?"),
                        actions: [
                          TextButton(
                            onPressed: () => Navigator.pop(context),
                            child: const Text("Kapat"),
                          ),
                          TextButton(
                            onPressed: () {
                              ScaffoldMessenger.of(context).showSnackBar(
                                SnackBar(content: Text("${e["ad"]}'a mesaj gönderildi (simülasyon)")),
                              );
                              Navigator.pop(context);
                            },
                            child: const Text("Mesaj Gönder"),
                          ),
                        ],
                      ),
                    );
                  },
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}
