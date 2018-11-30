# Overview

C++ is a multiparadigm language, and that unfortunately extends to error handling. The Nano codebase currently deals with errors by handling exceptions (in a few places where std or boost throws), boolean flags, integral error codes and std::error_code, along with an incompatible boost::error_code variety.

The problem extends beyond inconsistency:

* Composability is impeded
* It's hard to communicate error messages

`nano::error` is a utility class that is capable of holding and translating between the aforementioned error types. In addition, it supports conditionally setting error messages, ignoring errors conditions and lambda chaining.

## Assigning errors

A few examples of assigning std::error_code, boost::system::error_code, bool and exception types.
```
nano::error err;
err = nano::error_common::bad_seed;
err = boost::system::errc::address_not_available;
err = call_returns_bool_error ();

catch (std::runtime_error const & ex)
{ err = ex; }
```

## Conversion

```
nano::error err;

// Convert to error_code
std::error_code ec = err;

// Convert to bool
bool is_error = err;

// Bool conversion in conditional
if (!err)
{
    // No error, so we keep going
}
```

## Accepting error conditions

In some cases, certain error values are acceptable or even expected.

```
err = open (path).accept (nano::error_common::not_found);
```

## Error messages

`nano::error` automatically picks up error messages when available. This includes assignments of std::error_code, boost::system::error_code and std::exception and derived types.

The message is available through a call to `get_message ()`

### Set conditional error messages

While `std::error_code` always has an error message associated with it, they are sometimes too general.

You can set arbitrary error messages using `set_message` and, for chaining situations, `on_error`. The following will set the "Invalid RPC address" error message, but only if there's an error.

```
err = json.get_required<boost::asio::ip::address_v6> ("address", address)
      .on_error ("Invalid RPC address");
```

Sometimes the error message depends on the actual error (along with a generic default message)

```
err = json.get_required<boost::asio::ip::address_v6> ("address", address)
      .on_error (nano::error_rpc::invalid_format, "Unsupported RPC address format")
      .on_error (nano::error_rpc::reserved_range, "Reserved address range")
      .on_error ("Invalid RPC address");
```

Setting messages can be combined with `accept` (which must come first since it may reset the error):

```
err = json.get_required<boost::asio::ip::address_v6> ("address", address)
      .accept (nano::error_config::missing_value)
      .on_error ("Invalid RPC address");
```

## Error aware classes

The following optional design pattern makes error checking code a lot less verbose:

```
class jsonconfig : public nano::error_aware<nano::error&>
{
public:
	/** Required by nano::error_aware */
	nano::error & get_error () override
	{
		return error;
	}
	
	nano::error& get_required (...)
	{
		// Every public member must be a no-op if there's an error
		if (!error)
		{
			...implementation
		}
		return error;
	}

	...

private:
	nano::error error;
}
```

Call-site now looks like this, i.e no error handling boilerplate.
```
return json
    .get_optional<uint16_t> ("port", port, uint16_t(7076))
    .get_required<boost::asio::ip::address_v6> ("address", address);
    .get_optional<bool> ("enable_control", enable_control, false);
    .get_optional<uint64_t> ("frontier_request_limit", frontier_request_limit, false);
    .get_optional<uint64_t> ("chain_request_limit", chain_request_limit, false);
    .get_optional<uint8_t> ("max_json_depth", max_json_depth, max_json_depth);
    .json.get_error ();
```

Contrast this to something like:

```
if (!error)
{
	error = json.get_optional<uint16_t> ("port", port, uint16_t(7076));
}
if (!error)
{
	error = json.get_required<boost::asio::ip::address_v6> ("address", address);
}
if (!error)
{
	error = json.get_optional<bool> ("enable_control", enable_control, false);
 
	if (!error)
        {
            ...
        }
}

...etc

```

This approach is not always appropriate - in fact, functions returning std::error_code or nano::error should probably be the default. However, it can be suitable for builder-type classes as shown above.

# Lambda chaining

If a function returns nano::error, you can use the `.then(<lambda>)` function to conditionally execute a lambda

# References

The boost and std error_code unification trick is courtesy of https://breese.github.io/2016/06/18/unifying-error-codes.html