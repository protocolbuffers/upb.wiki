upb is a standalone implementation of protocol buffers written in C.  The primary goals are:

* performance, but without requiring compile-time per-message code generation.
* portability (ANSI C with no dependencies).
* small code size and memory footprint.

The core library is ANSI C and implements a table-based decoder.  However, there is an x86-64 specific JIT that can be used to deliver a significant (~3x) speedup over the table-based decoder.

# Design

upb's lowest layer is a stream-based decoder.  This means that your register callbacks with the decoder and these callbacks are called when a value is parsed, much like SAX for XML.  This is in contrast to Google's protobuf release, which takes a more DOM-like approach.

```cpp

  // Google protobuf approach: I create a message, and parse from the
  // string into the message.
  MyMessageType msg;
  msg.ParseFromString(str);

  // upb approach: I register callbacks that will be called
  // when specific values are parsed.
  upb::Handlers handlers;
  upb::FieldDef *f = m->GetFieldByName("my_field");
  handlers.RegisterValueCallback(f, &MyCallback, upb::Value(5));
  upb::Decoder d(&handlers);
  d.Reset(input_stream, closure);

  // Calls MyCallback() when "my_field" is parsed.
  d.Decode(); 

upb::Flow MyCallback(void *closure, upb::Value fval, upb::Value val) {
  // "closure" is our context where we can put our app's data for this message.
  // "fval" is the value we bound to this field when we registered the callback (5).
  // "val" is the value that was actually parsed for the message.
  MyMessage *m = (MyMessage*)closure;
  m->SetMyField(val);

  // Could return UPB_BREAK instead if we want to stop decoding now.
  return UPB_CONTINUE;
}
```

The streaming decoder takes more code to use and is therefore somewhat less convenient.  However it is significantly more efficient, and for applications that need to be maximally efficient, the extra work is worth it.

Also, you can efficiently layer a DOM-like model on top of a SAX-like model.  In other words, you could efficiently make upb's parser populate Google protobuf structs, and the result would be as efficient as what Google protobuf does already.  The reverse is not true -- implementing a SAX parser on top of a DOM-based parser is not efficient.