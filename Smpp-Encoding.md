Smpp Encoding

You can use `SmppEncodingService` for enconding

        client.SmppEncodingService = new SmppEncodingService();
        
        // OR        
        
        // from https://github.com/mediaburst/.NET-GSM-Encoding/blob/master/GSMEncoding.cs
        var enc = new JamaaTech.Smpp.Net.Lib.Util.GSMEncoding();
        // You can use any class inherits from System.Text.Encoding
        client.SmppEncodingService = new SmppEncodingService(enc);