```bash
gprof fastnetmon |cat 
Flat profile:

Each sample counts as 0.01 seconds.
  %   cumulative   self              self     total           
 time   seconds   seconds    calls  ns/call  ns/call  name    
 64.44     15.69    15.69 25965956   604.25   730.96  process_packet(simple_packet&)
 16.51     19.71     4.02                             zc_packet_consumer_thread(void*)
  7.43     21.52     1.81 75083839    24.11    32.23  patricia_search_best2
  3.61     22.40     0.88                             rr_distribution_func(pfring_zc_pkt_buff*, void*, void*)
  2.51     23.01     0.61 70693958     8.63     8.63  comp_with_mask
  2.38     23.59     0.58 33367572    17.38    93.80  get_packet_direction(unsigned int, unsigned int, unsigned long&)
  1.93     24.06     0.47 24918350    18.86   780.55  parse_packet_pf_ring(pfring_pkthdr const*, unsigned char const*, unsigned char const*)
  0.66     24.22     0.16 33323112     4.80     4.80  std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::find(unsigned long const&)
  0.53     24.35     0.13 76571378     1.70     1.70  patricia_search_best
  0.00     24.35     0.00      520     0.00     0.00  bool std::binary_search<char const*, char>(char const*, char const*, char const&)
  0.00     24.35     0.00      386     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool)
  0.00     24.35     0.00      198     0.00     0.00  boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manage(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type)
  0.00     24.35     0.00      198     0.00     0.00  boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manager(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type, mpl_::bool_<false>)
  0.00     24.35     0.00      132     0.00     0.00  boost::algorithm::detail::is_any_ofF<char>::~is_any_ofF()
  0.00     24.35     0.00       94     0.00     0.00  std::string* std::__uninitialized_copy<false>::__uninit_copy<std::string*, std::string*>(std::string*, std::string*, std::string*)
  0.00     24.35     0.00       88     0.00     0.00  boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >::token_finderF(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > const&)
  0.00     24.35     0.00       86     0.00     0.00  exec_with_stdin_params(std::string, std::string)
  0.00     24.35     0.00       72     0.00     0.00  void std::_Destroy_aux<false>::__destroy<std::string*>(std::string*, std::string*)
  0.00     24.35     0.00       66     0.00     0.00  boost::detail::function::function_obj_invoker2<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::invoke(boost::detail::function::function_buffer&, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>)
  0.00     24.35     0.00       66     0.00     0.00  boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> > boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >::operator()<__gnu_cxx::__normal_iterator<char*, std::string> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) const
  0.00     24.35     0.00       66     0.00     0.00  __gnu_cxx::__normal_iterator<char*, std::string> std::find_if<__gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char>)
  0.00     24.35     0.00       66     0.00     0.00  __gnu_cxx::__normal_iterator<char*, std::string> std::__find_if<__gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char>, std::random_access_iterator_tag)
  0.00     24.35     0.00       51     0.00     0.00  print_channel_speed(std::string, direction)
  0.00     24.35     0.00       47     0.00     0.00  std::vector<std::string, std::allocator<std::string> >::_M_check_len(unsigned long, char const*) const
  0.00     24.35     0.00       46     0.00     0.00  std::vector<std::string, std::allocator<std::string> >::_M_insert_aux(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string const&)
  0.00     24.35     0.00       36     0.00     0.00  bool boost::algorithm::detail::is_any_ofF<char>::operator()<char>(char) const
  0.00     24.35     0.00       34     0.00     0.00  boost::date_time::counted_time_system<boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config> >::add_time_duration(boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config> const&, boost::posix_time::time_duration)
  0.00     24.35     0.00       34     0.00     0.00  std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::_M_erase(std::_Rb_tree_node<std::pair<unsigned long const, conntrack_key_struct> >*)
  0.00     24.35     0.00       29     0.00     0.00  convert_ip_as_uint_to_string(unsigned int)
  0.00     24.35     0.00       28     0.00     0.00  draw_table(std::map<unsigned int, map_element, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >&, direction, bool, sort_type)
  0.00     24.35     0.00       26     0.00     0.00  boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config>::counted_time_rep(boost::gregorian::date const&, boost::posix_time::time_duration const&)
  0.00     24.35     0.00       26     0.00     0.00  void std::__introsort_loop<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, long, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, long, TrafficComparatorClass)
  0.00     24.35     0.00       23     0.00     0.00  timeval_subtract(timeval*, timeval*, timeval*)
  0.00     24.35     0.00       23     0.00     0.00  read_file_to_vector(std::string)
  0.00     24.35     0.00       22     0.00     0.00  boost::iterator_range<boost::range_iterator<std::string>::type> boost::as_literal<std::string>(std::string&)
  0.00     24.35     0.00       22     0.00     0.00  boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >::iterator_range<std::string>(std::string&, boost::iterator_range_detail::range_tag)
  0.00     24.35     0.00       22     0.00     0.00  boost::detail::function::has_empty_target(...)
  0.00     24.35     0.00       22     0.00     0.00  boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::increment()
  0.00     24.35     0.00       22     0.00     0.00  boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::split_iterator<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >)
  0.00     24.35     0.00       22     0.00     0.00  boost::algorithm::detail::is_any_ofF<char>::is_any_ofF(boost::algorithm::detail::is_any_ofF<char> const&)
  0.00     24.35     0.00       22     0.00     0.00  boost::algorithm::detail::find_iterator_base<__gnu_cxx::__normal_iterator<char*, std::string> >::find_iterator_base<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, int)
  0.00     24.35     0.00       22     0.00     0.00  void boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::assign_to<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >)
  0.00     24.35     0.00       22     0.00     0.00  boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::function2<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, boost::enable_if_c<boost::type_traits::ice_not<boost::is_integral<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::value>::value, int>::type)
  0.00     24.35     0.00       22     0.00     0.00  boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::operator()(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) const
  0.00     24.35     0.00       22     0.00     0.00  std::_Rb_tree<unsigned int, std::pair<unsigned int const, attack_details>, std::_Select1st<std::pair<unsigned int const, attack_details> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, attack_details> > >::find(unsigned int const&) const
  0.00     24.35     0.00       22     0.00     0.00  void std::__insertion_sort<char*>(char*, char*)
  0.00     24.35     0.00       22     0.00     0.00  void std::__introsort_loop<char*, long>(char*, char*, long)
  0.00     24.35     0.00       22     0.00     0.00  void std::__final_insertion_sort<char*>(char*, char*)
  0.00     24.35     0.00       21     0.00     0.00  std::pair<std::string const, std::string>::pair(std::string const&, std::string const&)
  0.00     24.35     0.00       21     0.00     0.00  std::pair<std::string const, std::string>::~pair()
  0.00     24.35     0.00       21     0.00     0.00  std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<std::string const, std::string> const&)
  0.00     24.35     0.00       21     0.00     0.00  std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<std::string const, std::string> >, std::pair<std::string const, std::string> const&)
  0.00     24.35     0.00       20     0.00     0.00  boost::date_time::gregorian_calendar_base<boost::date_time::year_month_day_base<boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day>, unsigned int>::day_number(boost::date_time::year_month_day_base<boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day> const&)
  0.00     24.35     0.00       20     0.00     0.00  std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > >::reserve(unsigned long)
  0.00     24.35     0.00       20     0.00     0.00  void std::sort<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass)
  0.00     24.35     0.00       19     0.00     0.00  void std::__insertion_sort<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass)
  0.00     24.35     0.00       18     0.00     0.00  std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::find(std::string const&) const
  0.00     24.35     0.00       18     0.00     0.00  std::map<std::string, std::string, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::operator[](std::string const&)
  0.00     24.35     0.00       16     0.00     0.00  std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::_Rb_tree(std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > > const&)
  0.00     24.35     0.00       15     0.00     0.00  print_ban_thresholds()
  0.00     24.35     0.00       13     0.00     0.00  get_pf_ring_stats()
  0.00     24.35     0.00       13     0.00     0.00  traffic_draw_programm()
  0.00     24.35     0.00       12     0.00     0.00  recalculate_speed()
  0.00     24.35     0.00        9     0.00     0.00  convert_string_to_integer(std::string)
  0.00     24.35     0.00        8     0.00     0.00  boost::condition_variable::condition_variable()
  0.00     24.35     0.00        8     0.00     0.00  std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::operator=(std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > > const&)
  0.00     24.35     0.00        5     0.00     0.00  boost::mutex::mutex()
  0.00     24.35     0.00        5     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_set_repeat()
  0.00     24.35     0.00        5     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::push_single_repeat(unsigned long, boost::re_detail::re_repeat const*, char const*, int)
  0.00     24.35     0.00        5     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_greedy_single_repeat(bool)
  0.00     24.35     0.00        5     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <unsigned int>(unsigned int const&)
  0.00     24.35     0.00        4     0.00     0.00  boost::shared_ptr<boost::detail::thread_data_base>::shared_ptr<boost::detail::thread_data<void (*)()> >(boost::detail::thread_data<void (*)()>*)
  0.00     24.35     0.00        4     0.00     0.00  boost::detail::weak_count::operator=(boost::detail::shared_count const&)
  0.00     24.35     0.00        4     0.00     0.00  boost::detail::shared_count::shared_count<boost::detail::thread_data<void (*)()> >(boost::detail::thread_data<void (*)()>*)
  0.00     24.35     0.00        4     0.00     0.00  boost::detail::sp_counted_base::release()
  0.00     24.35     0.00        4     0.00     0.00  boost::detail::thread_data_base::thread_data_base()
  0.00     24.35     0.00        4     0.00     0.00  boost::thread::thread<void (*)()>(void (*)(), boost::disable_if<boost::is_convertible<void (*&)(), boost::detail::thread_move_t<void (*)()> >, boost::thread::dummy*>::type)
  0.00     24.35     0.00        4     0.00     0.00  boost::exception::~exception()
  0.00     24.35     0.00        4     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_literal()
  0.00     24.35     0.00        4     0.00     0.00  void boost::enable_shared_from_this<boost::detail::thread_data_base>::_internal_accept_owner<boost::detail::thread_data_base, boost::detail::thread_data<void (*)()> >(boost::shared_ptr<boost::detail::thread_data_base> const*, boost::detail::thread_data<void (*)()>*) const
  0.00     24.35     0.00        3     0.00     0.00  file_exists(std::string)
  0.00     24.35     0.00        3     0.00     0.00  bind2core(int)
  0.00     24.35     0.00        3     0.00     0.00  conntrack_main_struct* std::__uninitialized_copy<false>::__uninit_copy<__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*>(__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, __gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*)
  0.00     24.35     0.00        3     0.00     0.00  std::map<unsigned long, std::vector<map_element, std::allocator<map_element> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::operator[](unsigned long const&)
  0.00     24.35     0.00        3     0.00     0.00  std::map<unsigned long, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::operator[](unsigned long const&)
  0.00     24.35     0.00        2     0.00     0.00  New_Patricia
  0.00     24.35     0.00        2     0.00     0.00  convert_ip_as_string_to_uint(std::string)
  0.00     24.35     0.00        2     0.00     0.00  conntrack_main_struct::conntrack_main_struct()
  0.00     24.35     0.00        2     0.00     0.00  conntrack_main_struct::~conntrack_main_struct()
  0.00     24.35     0.00        2     0.00     0.00  boost::exception_detail::copy_boost_exception(boost::exception*, boost::exception const*)
  0.00     24.35     0.00        2     0.00     0.00  boost::detail::shared_count::~shared_count()
  0.00     24.35     0.00        2     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [11]>(char const (&) [11])
  0.00     24.35     0.00        2     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [15]>(char const (&) [15])
  0.00     24.35     0.00        2     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [29]>(char const (&) [29])
  0.00     24.35     0.00        2     0.00     0.00  boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::operator[](int) const
  0.00     24.35     0.00        2     0.00     0.00  std::vector<map_element, std::allocator<map_element> >::vector(std::vector<map_element, std::allocator<map_element> > const&)
  0.00     24.35     0.00        2     0.00     0.00  std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::vector(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&)
  0.00     24.35     0.00        2     0.00     0.00  std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::~vector()
  0.00     24.35     0.00        2     0.00     0.00  std::_Rb_tree<unsigned int, std::pair<unsigned int const, map_element>, std::_Select1st<std::pair<unsigned int const, map_element> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned int const, map_element> const&)
  0.00     24.35     0.00        1     0.00     0.00  Deref_Prefix
  0.00     24.35     0.00        1     0.00     0.00  New_Prefix
  0.00     24.35     0.00        1     0.00     0.00  New_Prefix2
  0.00     24.35     0.00        1     0.00     0.00  Ref_Prefix
  0.00     24.35     0.00        1     0.00     0.00  _GLOBAL__sub_I_process_func_ptr
  0.00     24.35     0.00        1     0.00     0.00  _GLOBAL__sub_I_work_on_interfaces
  0.00     24.35     0.00        1     0.00     0.00  init_logging()
  0.00     24.35     0.00        1     0.00     0.00  zc_main_loop(char const*)
  0.00     24.35     0.00        1     0.00     0.00  folder_exists(std::string)
  0.00     24.35     0.00        1     0.00     0.00  is_cidr_subnet(char const*)
  0.00     24.35     0.00        1     0.00     0.00  max_packet_len(char const*)
  0.00     24.35     0.00        1     0.00     0.00  signal_handler(int)
  0.00     24.35     0.00        1     0.00     0.00  enable_core_dumps()
  0.00     24.35     0.00        1     0.00     0.00  zeroify_all_counters()
  0.00     24.35     0.00        1     0.00     0.00  load_our_networks_list()
  0.00     24.35     0.00        1     0.00     0.00  load_configuration_file()
  0.00     24.35     0.00        1     0.00     0.00  subnet_vectors_allocator(_prefix_t*, void*)
  0.00     24.35     0.00        1     0.00     0.00  get_cidr_mask_from_network_as_string(std::string)
  0.00     24.35     0.00        1     0.00     0.00  conntrack_main_struct::conntrack_main_struct(conntrack_main_struct const&)
  0.00     24.35     0.00        1     0.00     0.00  boost::shared_ptr<boost::exception_detail::clone_base const>::shared_ptr<boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>*)
  0.00     24.35     0.00        1     0.00     0.00  boost::shared_ptr<boost::exception_detail::clone_base const>::shared_ptr<boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>*)
  0.00     24.35     0.00        1     0.00     0.00  boost::shared_ptr<boost::detail::thread_data_base>::operator=(boost::shared_ptr<boost::detail::thread_data_base> const&)
  0.00     24.35     0.00        1     0.00     0.00  boost::shared_ptr<boost::re_detail::named_subexpressions>::operator=(boost::shared_ptr<boost::re_detail::named_subexpressions> const&)
  0.00     24.35     0.00        1     0.00     0.00  boost::basic_regex<char, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::basic_regex(char const*, unsigned int)
  0.00     24.35     0.00        1     0.00     0.00  void boost::this_thread::sleep<boost::date_time::subsecond_duration<boost::posix_time::time_duration, 1000l> >(boost::date_time::subsecond_duration<boost::posix_time::time_duration, 1000l> const&)
  0.00     24.35     0.00        1     0.00     0.00  boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_second(char const*)
  0.00     24.35     0.00        1     0.00     0.00  boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_size(unsigned long, char const*, char const*)
  0.00     24.35     0.00        1     0.00     0.00  boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_first(char const*)
  0.00     24.35     0.00        1     0.00     0.00  boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::~match_results()
  0.00     24.35     0.00        1     0.00     0.00  boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>::clone_impl(boost::exception_detail::bad_alloc_ const&)
  0.00     24.35     0.00        1     0.00     0.00  boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>::clone_impl(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> const&)
  0.00     24.35     0.00        1     0.00     0.00  boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>::clone_impl(boost::exception_detail::bad_exception_ const&)
  0.00     24.35     0.00        1     0.00     0.00  boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>::clone_impl(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> const&)
  0.00     24.35     0.00        1     0.00     0.00  boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_alloc_>()
  0.00     24.35     0.00        1     0.00     0.00  boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_exception_>()
  0.00     24.35     0.00        1     0.00     0.00  boost::detail::shared_count::shared_count<boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>*)
  0.00     24.35     0.00        1     0.00     0.00  boost::detail::shared_count::shared_count<boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>*)
  0.00     24.35     0.00        1     0.00     0.00  boost::thread::thread(boost::detail::thread_move_t<boost::thread>)
  0.00     24.35     0.00        1     0.00     0.00  boost::thread::operator=(boost::detail::thread_move_t<boost::thread>)
  0.00     24.35     0.00        1     0.00     0.00  std::vector<std::string, std::allocator<std::string> >& boost::algorithm::iter_split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >)
  0.00     24.35     0.00        1     0.00     0.00  boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > boost::algorithm::token_finder<boost::algorithm::detail::is_any_ofF<char> >(boost::algorithm::detail::is_any_ofF<char>, boost::algorithm::token_compress_mode_type)
  0.00     24.35     0.00        1     0.00     0.00  std::vector<std::string, std::allocator<std::string> >& boost::algorithm::split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::is_any_ofF<char> >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::is_any_ofF<char>, boost::algorithm::token_compress_mode_type)
  0.00     24.35     0.00        1     0.00     0.00  boost::algorithm::detail::is_any_ofF<char>::is_any_ofF<boost::iterator_range<char const*> >(boost::iterator_range<char const*> const&)
  0.00     24.35     0.00        1     0.00     0.00  boost::date_time::microsec_clock<boost::posix_time::ptime>::create_time(tm* (*)(long const*, tm*))
  0.00     24.35     0.00        1     0.00     0.00  boost::date_time::c_time::gmtime(long const*, tm*)
  0.00     24.35     0.00        1     0.00     0.00  boost::gregorian::date::date(boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day)
  0.00     24.35     0.00        1     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_match()
  0.00     24.35     0.00        1     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_prefix()
  0.00     24.35     0.00        1     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_end_line()
  0.00     24.35     0.00        1     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_startmark()
  0.00     24.35     0.00        1     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_all_states()
  0.00     24.35     0.00        1     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_start_line()
  0.00     24.35     0.00        1     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_recursion_stopper(bool)
  0.00     24.35     0.00        1     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind(bool)
  0.00     24.35     0.00        1     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_imp()
  0.00     24.35     0.00        1     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::perl_matcher(char const*, char const*, boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >&, boost::basic_regex<char, boost::regex_traits<char, boost::cpp_regex_traits<char> > > const&, boost::regex_constants::_match_flags, char const*)
  0.00     24.35     0.00        1     0.00     0.00  boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::~perl_matcher()
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [10]>(char const (&) [10])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [16]>(char const (&) [16])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [17]>(char const (&) [17])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [21]>(char const (&) [21])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [23]>(char const (&) [23])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [24]>(char const (&) [24])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [27]>(char const (&) [27])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [32]>(char const (&) [32])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [36]>(char const (&) [36])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [40]>(char const (&) [40])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [41]>(char const (&) [41])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [43]>(char const (&) [43])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [63]>(char const (&) [63])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [64]>(char const (&) [64])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [76]>(char const (&) [76])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [9]>(char const (&) [9])
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <std::string>(std::string const&)
  0.00     24.35     0.00        1     0.00     0.00  log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <unsigned long>(unsigned long const&)
  0.00     24.35     0.00        1     0.00     0.00  std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > >::_M_check_len(unsigned long, char const*) const
  0.00     24.35     0.00        1     0.00     0.00  void std::_Destroy_aux<false>::__destroy<conntrack_main_struct*>(conntrack_main_struct*, conntrack_main_struct*)
  0.00     24.35     0.00        1     0.00     0.00  void std::_Destroy_aux<false>::__destroy<boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*>(boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*, boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*)
  0.00     24.35     0.00        1     0.00     0.00  std::string* std::__uninitialized_copy<false>::__uninit_copy<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string*>(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string*)
  0.00     24.35     0.00        1     0.00     0.00  void std::__uninitialized_fill_n<false>::__uninit_fill_n<conntrack_main_struct*, unsigned long, conntrack_main_struct>(conntrack_main_struct*, unsigned long, conntrack_main_struct const&)
  0.00     24.35     0.00        1     0.00     0.00  std::vector<map_element, std::allocator<map_element> >::operator=(std::vector<map_element, std::allocator<map_element> > const&)
  0.00     24.35     0.00        1     0.00     0.00  std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::vector(unsigned long, conntrack_main_struct const&, std::allocator<conntrack_main_struct> const&)
  0.00     24.35     0.00        1     0.00     0.00  std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::operator=(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&)
  0.00     24.35     0.00        1     0.00     0.00  std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > >::_M_fill_insert(__gnu_cxx::__normal_iterator<boost::sub_match<char const*>*, std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > > >, unsigned long, boost::sub_match<char const*> const&)
  0.00     24.35     0.00        1     0.00     0.00  void std::vector<std::string, std::allocator<std::string> >::_M_range_insert<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > > >(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::forward_iterator_tag)
  0.00     24.35     0.00        1     0.00     0.00  std::vector<std::string, std::allocator<std::string> >::vector<boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default> >(boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, std::allocator<std::string> const&)
  0.00     24.35     0.00        1     0.00     0.00  std::vector<std::string, std::allocator<std::string> >::~vector()
  0.00     24.35     0.00        1     0.00     0.00  std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_unique(std::pair<std::string const, std::string> const&)
  0.00     24.35     0.00        1     0.00     0.00  std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_erase(std::_Rb_tree_node<std::pair<std::string const, std::string> >*)
  0.00     24.35     0.00        1     0.00     0.00  std::_Rb_tree<unsigned int, std::pair<unsigned int const, map_element>, std::_Select1st<std::pair<unsigned int const, map_element> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >::_M_insert_unique(std::pair<unsigned int const, map_element> const&)
  0.00     24.35     0.00        1     0.00     0.00  std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&)
  0.00     24.35     0.00        1     0.00     0.00  std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_unique(std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&)
  0.00     24.35     0.00        1     0.00     0.00  std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&)
  0.00     24.35     0.00        1     0.00     0.00  std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&)
  0.00     24.35     0.00        1     0.00     0.00  std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_unique(std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&)
  0.00     24.35     0.00        1     0.00     0.00  std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&)
  0.00     24.35     0.00        1     0.00     0.00  ascii2prefix
  0.00     24.35     0.00        1     0.00     0.00  make_and_lookup
  0.00     24.35     0.00        1     0.00     0.00  my_inet_pton
  0.00     24.35     0.00        1     0.00     0.00  patricia_lookup
  0.00     24.35     0.00        1     0.00     0.00  patricia_process

 %         the percentage of the total running time of the
time       program used by this function.

cumulative a running sum of the number of seconds accounted
 seconds   for by this function and those listed above it.

 self      the number of seconds accounted for by this
seconds    function alone.  This is the major sort for this
           listing.

calls      the number of times this function was invoked, if
           this function is profiled, else blank.
 
 self      the average number of milliseconds spent in this
ms/call    function per call, if this function is profiled,
	   else blank.

 total     the average number of milliseconds spent in this
ms/call    function and its descendents per call, if this 
	   function is profiled, else blank.

name       the name of the function.  This is the minor sort
           for this listing. The index shows the location of
	   the function in the gprof listing. If the index is
	   in parenthesis it shows where it would appear in
	   the gprof listing if it were to be printed.


		     Call graph (explanation follows)


granularity: each sample hit covers 4 byte(s) for 0.04% of 24.35 seconds

index % time    self  children    called     name
                                                 <spontaneous>
[1]     96.4    4.02   19.45                 zc_packet_consumer_thread(void*) [1]
                0.47   18.98 24918350/24918350     parse_packet_pf_ring(pfring_pkthdr const*, unsigned char const*, unsigned char const*) [2]
                0.00    0.00       3/3           bind2core(int) [111]
-----------------------------------------------
                0.47   18.98 24918350/24918350     zc_packet_consumer_thread(void*) [1]
[2]     79.9    0.47   18.98 24918350         parse_packet_pf_ring(pfring_pkthdr const*, unsigned char const*, unsigned char const*) [2]
               15.69    3.29 25965956/25965956     process_packet(simple_packet&) [3]
-----------------------------------------------
               15.69    3.29 25965956/25965956     parse_packet_pf_ring(pfring_pkthdr const*, unsigned char const*, unsigned char const*) [2]
[3]     77.9   15.69    3.29 25965956         process_packet(simple_packet&) [3]
                0.58    2.55 33367572/33367572     get_packet_direction(unsigned int, unsigned int, unsigned long&) [4]
                0.16    0.00 33323112/33323112     std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::find(unsigned long const&) [8]
-----------------------------------------------
                0.58    2.55 33367572/33367572     process_packet(simple_packet&) [3]
[4]     12.9    0.58    2.55 33367572         get_packet_direction(unsigned int, unsigned int, unsigned long&) [4]
                1.81    0.61 75083839/75083839     patricia_search_best2 [5]
                0.13    0.00 76571378/76571378     patricia_search_best [9]
-----------------------------------------------
                1.81    0.61 75083839/75083839     get_packet_direction(unsigned int, unsigned int, unsigned long&) [4]
[5]      9.9    1.81    0.61 75083839         patricia_search_best2 [5]
                0.61    0.00 70693958/70693958     comp_with_mask [7]
-----------------------------------------------
                                                 <spontaneous>
[6]      3.6    0.88    0.00                 rr_distribution_func(pfring_zc_pkt_buff*, void*, void*) [6]
-----------------------------------------------
                0.61    0.00 70693958/70693958     patricia_search_best2 [5]
[7]      2.5    0.61    0.00 70693958         comp_with_mask [7]
-----------------------------------------------
                0.16    0.00 33323112/33323112     process_packet(simple_packet&) [3]
[8]      0.7    0.16    0.00 33323112         std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::find(unsigned long const&) [8]
-----------------------------------------------
                0.13    0.00 76571378/76571378     get_packet_direction(unsigned int, unsigned int, unsigned long&) [4]
[9]      0.5    0.13    0.00 76571378         patricia_search_best [9]
-----------------------------------------------
                0.00    0.00       2/2           main [28]
[10]     0.0    0.00    0.00       2         New_Patricia [10]
-----------------------------------------------
                0.00    0.00       1/1           make_and_lookup [16]
[11]     0.0    0.00    0.00       1         Deref_Prefix [11]
-----------------------------------------------
                0.00    0.00       1/1           ascii2prefix [15]
[12]     0.0    0.00    0.00       1         New_Prefix [12]
-----------------------------------------------
                0.00    0.00       1/1           ascii2prefix [15]
[13]     0.0    0.00    0.00       1         New_Prefix2 [13]
-----------------------------------------------
                0.00    0.00       1/1           patricia_lookup [18]
[14]     0.0    0.00    0.00       1         Ref_Prefix [14]
-----------------------------------------------
                0.00    0.00       1/1           make_and_lookup [16]
[15]     0.0    0.00    0.00       1         ascii2prefix [15]
                0.00    0.00       1/1           my_inet_pton [17]
                0.00    0.00       1/1           New_Prefix2 [13]
                0.00    0.00       1/1           New_Prefix [12]
-----------------------------------------------
                0.00    0.00       1/1           load_our_networks_list() [138]
[16]     0.0    0.00    0.00       1         make_and_lookup [16]
                0.00    0.00       1/1           ascii2prefix [15]
                0.00    0.00       1/1           Deref_Prefix [11]
                0.00    0.00       1/1           patricia_lookup [18]
-----------------------------------------------
                0.00    0.00       1/1           ascii2prefix [15]
[17]     0.0    0.00    0.00       1         my_inet_pton [17]
-----------------------------------------------
                0.00    0.00       1/1           make_and_lookup [16]
[18]     0.0    0.00    0.00       1         patricia_lookup [18]
                0.00    0.00       1/1           Ref_Prefix [14]
-----------------------------------------------
                0.00    0.00       1/1           load_our_networks_list() [138]
[19]     0.0    0.00    0.00       1         patricia_process [19]
                0.00    0.00       1/1           subnet_vectors_allocator(_prefix_t*, void*) [140]
-----------------------------------------------
                0.00    0.00      36/520         bool boost::algorithm::detail::is_any_ofF<char>::operator()<char>(char) const [55]
                0.00    0.00      86/520         boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> > boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >::operator()<__gnu_cxx::__normal_iterator<char*, std::string> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) const [49]
                0.00    0.00     398/520         __gnu_cxx::__normal_iterator<char*, std::string> std::__find_if<__gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char>, std::random_access_iterator_tag) [51]
[39]     0.0    0.00    0.00     520         bool std::binary_search<char const*, char>(char const*, char const*, char const&) [39]
-----------------------------------------------
                0.00    0.00       2/386         init_logging() [130]
                0.00    0.00       7/386         load_our_networks_list() [138]
                0.00    0.00      19/386         draw_table(std::map<unsigned int, map_element, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >&, direction, bool, sort_type) [59]
                0.00    0.00      21/386         std::pair<std::string const, std::string>::~pair() [79]
                0.00    0.00      22/386         boost::iterator_range<boost::range_iterator<std::string>::type> boost::as_literal<std::string>(std::string&) [64]
                0.00    0.00      29/386         void std::_Destroy_aux<false>::__destroy<std::string*>(std::string*, std::string*) [47]
                0.00    0.00      42/386         std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_erase(std::_Rb_tree_node<std::pair<std::string const, std::string> >*) [212]
                0.00    0.00      45/386         read_file_to_vector(std::string) [63]
                0.00    0.00      61/386         load_configuration_file() [139]
                0.00    0.00     138/386         traffic_draw_programm() [91]
[40]     0.0    0.00    0.00     386         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [40]
-----------------------------------------------
                0.00    0.00       4/198         std::vector<std::string, std::allocator<std::string> >::vector<boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default> >(boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, std::allocator<std::string> const&) [209]
                0.00    0.00       5/198         std::vector<std::string, std::allocator<std::string> >& boost::algorithm::iter_split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [163]
                0.00    0.00     189/198         load_configuration_file() [139]
[41]     0.0    0.00    0.00     198         boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manage(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type) [41]
                0.00    0.00     198/198         boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manager(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type, mpl_::bool_<false>) [42]
-----------------------------------------------
                0.00    0.00     198/198         boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manage(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type) [41]
[42]     0.0    0.00    0.00     198         boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manager(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type, mpl_::bool_<false>) [42]
                0.00    0.00     110/132         boost::algorithm::detail::is_any_ofF<char>::~is_any_ofF() [43]
                0.00    0.00      88/88          boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >::token_finderF(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > const&) [45]
-----------------------------------------------
                0.00    0.00      22/132         void boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::assign_to<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [71]
                0.00    0.00     110/132         boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manager(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type, mpl_::bool_<false>) [42]
[43]     0.0    0.00    0.00     132         boost::algorithm::detail::is_any_ofF<char>::~is_any_ofF() [43]
-----------------------------------------------
                0.00    0.00       2/94          void std::vector<std::string, std::allocator<std::string> >::_M_range_insert<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > > >(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::forward_iterator_tag) [208]
                0.00    0.00      92/94          std::vector<std::string, std::allocator<std::string> >::_M_insert_aux(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string const&) [54]
[44]     0.0    0.00    0.00      94         std::string* std::__uninitialized_copy<false>::__uninit_copy<std::string*, std::string*>(std::string*, std::string*, std::string*) [44]
-----------------------------------------------
                0.00    0.00      88/88          boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manager(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type, mpl_::bool_<false>) [42]
[45]     0.0    0.00    0.00      88         boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >::token_finderF(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > const&) [45]
-----------------------------------------------
                0.00    0.00       1/86          void std::vector<std::string, std::allocator<std::string> >::_M_range_insert<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > > >(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::forward_iterator_tag) [208]
                0.00    0.00      18/86          std::map<std::string, std::string, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::operator[](std::string const&) [87]
                0.00    0.00      21/86          load_configuration_file() [139]
                0.00    0.00      46/86          std::vector<std::string, std::allocator<std::string> >::_M_insert_aux(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string const&) [54]
[46]     0.0    0.00    0.00      86         exec_with_stdin_params(std::string, std::string) [46]
-----------------------------------------------
                0.00    0.00       1/72          get_cidr_mask_from_network_as_string(std::string) [141]
                0.00    0.00       1/72          load_our_networks_list() [138]
                0.00    0.00       1/72          std::vector<std::string, std::allocator<std::string> >::~vector() [210]
                0.00    0.00       1/72          std::vector<std::string, std::allocator<std::string> >& boost::algorithm::iter_split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [163]
                0.00    0.00       1/72          void std::vector<std::string, std::allocator<std::string> >::_M_range_insert<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > > >(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::forward_iterator_tag) [208]
                0.00    0.00      21/72          load_configuration_file() [139]
                0.00    0.00      46/72          std::vector<std::string, std::allocator<std::string> >::_M_insert_aux(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string const&) [54]
[47]     0.0    0.00    0.00      72         void std::_Destroy_aux<false>::__destroy<std::string*>(std::string*, std::string*) [47]
                0.00    0.00      29/386         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [40]
-----------------------------------------------
                0.00    0.00      22/66          boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::operator()(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) const [73]
                0.00    0.00      44/66          read_file_to_vector(std::string) [63]
[48]     0.0    0.00    0.00      66         boost::detail::function::function_obj_invoker2<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::invoke(boost::detail::function::function_buffer&, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) [48]
                0.00    0.00      66/66          boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> > boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >::operator()<__gnu_cxx::__normal_iterator<char*, std::string> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) const [49]
-----------------------------------------------
                0.00    0.00      66/66          boost::detail::function::function_obj_invoker2<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::invoke(boost::detail::function::function_buffer&, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) [48]
[49]     0.0    0.00    0.00      66         boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> > boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >::operator()<__gnu_cxx::__normal_iterator<char*, std::string> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) const [49]
                0.00    0.00      86/520         bool std::binary_search<char const*, char>(char const*, char const*, char const&) [39]
                0.00    0.00      66/66          __gnu_cxx::__normal_iterator<char*, std::string> std::find_if<__gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char>) [50]
-----------------------------------------------
                0.00    0.00      66/66          boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> > boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >::operator()<__gnu_cxx::__normal_iterator<char*, std::string> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) const [49]
[50]     0.0    0.00    0.00      66         __gnu_cxx::__normal_iterator<char*, std::string> std::find_if<__gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char>) [50]
                0.00    0.00      66/66          __gnu_cxx::__normal_iterator<char*, std::string> std::__find_if<__gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char>, std::random_access_iterator_tag) [51]
-----------------------------------------------
                0.00    0.00      66/66          __gnu_cxx::__normal_iterator<char*, std::string> std::find_if<__gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char>) [50]
[51]     0.0    0.00    0.00      66         __gnu_cxx::__normal_iterator<char*, std::string> std::__find_if<__gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char>, std::random_access_iterator_tag) [51]
                0.00    0.00     398/520         bool std::binary_search<char const*, char>(char const*, char const*, char const&) [39]
                0.00    0.00      36/36          bool boost::algorithm::detail::is_any_ofF<char>::operator()<char>(char) const [55]
-----------------------------------------------
                0.00    0.00      51/51          traffic_draw_programm() [91]
[52]     0.0    0.00    0.00      51         print_channel_speed(std::string, direction) [52]
-----------------------------------------------
                0.00    0.00       1/47          void std::vector<std::string, std::allocator<std::string> >::_M_range_insert<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > > >(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::forward_iterator_tag) [208]
                0.00    0.00      46/47          std::vector<std::string, std::allocator<std::string> >::_M_insert_aux(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string const&) [54]
[53]     0.0    0.00    0.00      47         std::vector<std::string, std::allocator<std::string> >::_M_check_len(unsigned long, char const*) const [53]
-----------------------------------------------
                0.00    0.00      46/46          read_file_to_vector(std::string) [63]
[54]     0.0    0.00    0.00      46         std::vector<std::string, std::allocator<std::string> >::_M_insert_aux(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string const&) [54]
                0.00    0.00      92/94          std::string* std::__uninitialized_copy<false>::__uninit_copy<std::string*, std::string*>(std::string*, std::string*, std::string*) [44]
                0.00    0.00      46/47          std::vector<std::string, std::allocator<std::string> >::_M_check_len(unsigned long, char const*) const [53]
                0.00    0.00      46/86          exec_with_stdin_params(std::string, std::string) [46]
                0.00    0.00      46/72          void std::_Destroy_aux<false>::__destroy<std::string*>(std::string*, std::string*) [47]
-----------------------------------------------
                0.00    0.00      36/36          __gnu_cxx::__normal_iterator<char*, std::string> std::__find_if<__gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char>, std::random_access_iterator_tag) [51]
[55]     0.0    0.00    0.00      36         bool boost::algorithm::detail::is_any_ofF<char>::operator()<char>(char) const [55]
                0.00    0.00      36/520         bool std::binary_search<char const*, char>(char const*, char const*, char const&) [39]
-----------------------------------------------
                0.00    0.00       1/34          cleanup_ban_list() [231]
                0.00    0.00       1/34          void boost::this_thread::sleep<boost::date_time::subsecond_duration<boost::posix_time::time_duration, 1000l> >(boost::date_time::subsecond_duration<boost::posix_time::time_duration, 1000l> const&) [148]
                0.00    0.00      15/34          calculation_thread() [235]
                0.00    0.00      17/34          recalculate_speed_thread_handler() [261]
[56]     0.0    0.00    0.00      34         boost::date_time::counted_time_system<boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config> >::add_time_duration(boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config> const&, boost::posix_time::time_duration) [56]
-----------------------------------------------
                0.00    0.00       2/34          std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_erase(std::_Rb_tree_node<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >*) [634]
                0.00    0.00       8/34          std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::operator=(std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > > const&) [95]
                0.00    0.00      10/34          subnet_vectors_allocator(_prefix_t*, void*) [140]
                0.00    0.00      14/34          conntrack_main_struct::~conntrack_main_struct() [117]
[57]     0.0    0.00    0.00      34         std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::_M_erase(std::_Rb_tree_node<std::pair<unsigned long const, conntrack_key_struct> >*) [57]
-----------------------------------------------
                0.00    0.00      29/29          draw_table(std::map<unsigned int, map_element, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >&, direction, bool, sort_type) [59]
[58]     0.0    0.00    0.00      29         convert_ip_as_uint_to_string(unsigned int) [58]
-----------------------------------------------
                0.00    0.00      28/28          traffic_draw_programm() [91]
[59]     0.0    0.00    0.00      28         draw_table(std::map<unsigned int, map_element, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >&, direction, bool, sort_type) [59]
                0.00    0.00      29/29          convert_ip_as_uint_to_string(unsigned int) [58]
                0.00    0.00      22/22          std::_Rb_tree<unsigned int, std::pair<unsigned int const, attack_details>, std::_Select1st<std::pair<unsigned int const, attack_details> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, attack_details> > >::find(unsigned int const&) const [74]
                0.00    0.00      20/20          std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > >::reserve(unsigned long) [83]
                0.00    0.00      20/20          void std::sort<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass) [84]
                0.00    0.00      19/386         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [40]
-----------------------------------------------
                0.00    0.00       1/26          cleanup_ban_list() [231]
                0.00    0.00       1/26          boost::date_time::microsec_clock<boost::posix_time::ptime>::create_time(tm* (*)(long const*, tm*)) [167]
                0.00    0.00       9/26          calculation_thread() [235]
                0.00    0.00      15/26          recalculate_speed_thread_handler() [261]
[60]     0.0    0.00    0.00      26         boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config>::counted_time_rep(boost::gregorian::date const&, boost::posix_time::time_duration const&) [60]
-----------------------------------------------
                0.00    0.00      26/26          void std::sort<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass) [84]
[61]     0.0    0.00    0.00      26         void std::__introsort_loop<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, long, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, long, TrafficComparatorClass) [61]
-----------------------------------------------
                0.00    0.00       9/23          recalculate_speed() [92]
                0.00    0.00      14/23          traffic_draw_programm() [91]
[62]     0.0    0.00    0.00      23         timeval_subtract(timeval*, timeval*, timeval*) [62]
-----------------------------------------------
                0.00    0.00       1/23          load_our_networks_list() [138]
                0.00    0.00       1/23          std::vector<std::string, std::allocator<std::string> >::vector<boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default> >(boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, std::allocator<std::string> const&) [209]
                0.00    0.00      21/23          load_configuration_file() [139]
[63]     0.0    0.00    0.00      23         read_file_to_vector(std::string) [63]
                0.00    0.00      46/46          std::vector<std::string, std::allocator<std::string> >::_M_insert_aux(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string const&) [54]
                0.00    0.00      45/386         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [40]
                0.00    0.00      44/66          boost::detail::function::function_obj_invoker2<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::invoke(boost::detail::function::function_buffer&, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) [48]
-----------------------------------------------
                0.00    0.00       1/22          std::vector<std::string, std::allocator<std::string> >& boost::algorithm::iter_split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [163]
                0.00    0.00      21/22          load_configuration_file() [139]
[64]     0.0    0.00    0.00      22         boost::iterator_range<boost::range_iterator<std::string>::type> boost::as_literal<std::string>(std::string&) [64]
                0.00    0.00      22/22          boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >::iterator_range<std::string>(std::string&, boost::iterator_range_detail::range_tag) [65]
                0.00    0.00      22/386         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [40]
-----------------------------------------------
                0.00    0.00      22/22          boost::iterator_range<boost::range_iterator<std::string>::type> boost::as_literal<std::string>(std::string&) [64]
[65]     0.0    0.00    0.00      22         boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >::iterator_range<std::string>(std::string&, boost::iterator_range_detail::range_tag) [65]
-----------------------------------------------
                0.00    0.00      22/22          void boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::assign_to<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [71]
[66]     0.0    0.00    0.00      22         boost::detail::function::has_empty_target(...) [66]
-----------------------------------------------
                0.00    0.00      22/22          boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::split_iterator<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [68]
[67]     0.0    0.00    0.00      22         boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::increment() [67]
                0.00    0.00      22/22          boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::operator()(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) const [73]
-----------------------------------------------
                0.00    0.00       1/22          std::vector<std::string, std::allocator<std::string> >& boost::algorithm::iter_split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [163]
                0.00    0.00      21/22          load_configuration_file() [139]
[68]     0.0    0.00    0.00      22         boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::split_iterator<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [68]
                0.00    0.00      22/22          boost::algorithm::detail::find_iterator_base<__gnu_cxx::__normal_iterator<char*, std::string> >::find_iterator_base<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, int) [70]
                0.00    0.00      22/22          boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::increment() [67]
-----------------------------------------------
                0.00    0.00      22/22          void boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::assign_to<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [71]
[69]     0.0    0.00    0.00      22         boost::algorithm::detail::is_any_ofF<char>::is_any_ofF(boost::algorithm::detail::is_any_ofF<char> const&) [69]
-----------------------------------------------
                0.00    0.00      22/22          boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::split_iterator<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [68]
[70]     0.0    0.00    0.00      22         boost::algorithm::detail::find_iterator_base<__gnu_cxx::__normal_iterator<char*, std::string> >::find_iterator_base<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, int) [70]
                0.00    0.00      22/22          boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::function2<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, boost::enable_if_c<boost::type_traits::ice_not<boost::is_integral<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::value>::value, int>::type) [72]
-----------------------------------------------
                0.00    0.00      22/22          boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::function2<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, boost::enable_if_c<boost::type_traits::ice_not<boost::is_integral<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::value>::value, int>::type) [72]
[71]     0.0    0.00    0.00      22         void boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::assign_to<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [71]
                0.00    0.00      22/22          boost::detail::function::has_empty_target(...) [66]
                0.00    0.00      22/22          boost::algorithm::detail::is_any_ofF<char>::is_any_ofF(boost::algorithm::detail::is_any_ofF<char> const&) [69]
                0.00    0.00      22/132         boost::algorithm::detail::is_any_ofF<char>::~is_any_ofF() [43]
-----------------------------------------------
                0.00    0.00      22/22          boost::algorithm::detail::find_iterator_base<__gnu_cxx::__normal_iterator<char*, std::string> >::find_iterator_base<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, int) [70]
[72]     0.0    0.00    0.00      22         boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::function2<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, boost::enable_if_c<boost::type_traits::ice_not<boost::is_integral<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::value>::value, int>::type) [72]
                0.00    0.00      22/22          void boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::assign_to<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [71]
-----------------------------------------------
                0.00    0.00      22/22          boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::increment() [67]
[73]     0.0    0.00    0.00      22         boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::operator()(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) const [73]
                0.00    0.00      22/66          boost::detail::function::function_obj_invoker2<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::invoke(boost::detail::function::function_buffer&, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) [48]
-----------------------------------------------
                0.00    0.00      22/22          draw_table(std::map<unsigned int, map_element, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >&, direction, bool, sort_type) [59]
[74]     0.0    0.00    0.00      22         std::_Rb_tree<unsigned int, std::pair<unsigned int const, attack_details>, std::_Select1st<std::pair<unsigned int const, attack_details> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, attack_details> > >::find(unsigned int const&) const [74]
-----------------------------------------------
                0.00    0.00       1/22          get_cidr_mask_from_network_as_string(std::string) [141]
                0.00    0.00      21/22          load_configuration_file() [139]
[75]     0.0    0.00    0.00      22         void std::__insertion_sort<char*>(char*, char*) [75]
-----------------------------------------------
                0.00    0.00       1/22          boost::algorithm::detail::is_any_ofF<char>::is_any_ofF<boost::iterator_range<char const*> >(boost::iterator_range<char const*> const&) [166]
                0.00    0.00      21/22          load_configuration_file() [139]
[76]     0.0    0.00    0.00      22         void std::__introsort_loop<char*, long>(char*, char*, long) [76]
-----------------------------------------------
                0.00    0.00       1/22          get_cidr_mask_from_network_as_string(std::string) [141]
                0.00    0.00      21/22          load_configuration_file() [139]
[77]     0.0    0.00    0.00      22         void std::__final_insertion_sort<char*>(char*, char*) [77]
-----------------------------------------------
                0.00    0.00      21/21          load_configuration_file() [139]
[78]     0.0    0.00    0.00      21         std::pair<std::string const, std::string>::pair(std::string const&, std::string const&) [78]
-----------------------------------------------
                0.00    0.00      21/21          load_configuration_file() [139]
[79]     0.0    0.00    0.00      21         std::pair<std::string const, std::string>::~pair() [79]
                0.00    0.00      21/386         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [40]
-----------------------------------------------
                0.00    0.00       1/21          std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_unique(std::pair<std::string const, std::string> const&) [211]
                0.00    0.00      20/21          std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<std::string const, std::string> >, std::pair<std::string const, std::string> const&) [81]
[80]     0.0    0.00    0.00      21         std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<std::string const, std::string> const&) [80]
-----------------------------------------------
                0.00    0.00      21/21          load_configuration_file() [139]
[81]     0.0    0.00    0.00      21         std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<std::string const, std::string> >, std::pair<std::string const, std::string> const&) [81]
                0.00    0.00      20/21          std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<std::string const, std::string> const&) [80]
                0.00    0.00       1/1           std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_unique(std::pair<std::string const, std::string> const&) [211]
-----------------------------------------------
                0.00    0.00       1/20          cleanup_ban_list() [231]
                0.00    0.00       1/20          boost::gregorian::date::date(boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day) [169]
                0.00    0.00       8/20          recalculate_speed_thread_handler() [261]
                0.00    0.00      10/20          calculation_thread() [235]
[82]     0.0    0.00    0.00      20         boost::date_time::gregorian_calendar_base<boost::date_time::year_month_day_base<boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day>, unsigned int>::day_number(boost::date_time::year_month_day_base<boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day> const&) [82]
-----------------------------------------------
                0.00    0.00      20/20          draw_table(std::map<unsigned int, map_element, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >&, direction, bool, sort_type) [59]
[83]     0.0    0.00    0.00      20         std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > >::reserve(unsigned long) [83]
-----------------------------------------------
                0.00    0.00      20/20          draw_table(std::map<unsigned int, map_element, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >&, direction, bool, sort_type) [59]
[84]     0.0    0.00    0.00      20         void std::sort<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass) [84]
                0.00    0.00      26/26          void std::__introsort_loop<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, long, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, long, TrafficComparatorClass) [61]
                0.00    0.00      19/19          void std::__insertion_sort<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass) [85]
-----------------------------------------------
                0.00    0.00      19/19          void std::sort<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass) [84]
[85]     0.0    0.00    0.00      19         void std::__insertion_sort<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass) [85]
-----------------------------------------------
                0.00    0.00      18/18          load_configuration_file() [139]
[86]     0.0    0.00    0.00      18         std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::find(std::string const&) const [86]
-----------------------------------------------
                0.00    0.00      18/18          load_configuration_file() [139]
[87]     0.0    0.00    0.00      18         std::map<std::string, std::string, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::operator[](std::string const&) [87]
                0.00    0.00      18/86          exec_with_stdin_params(std::string, std::string) [46]
-----------------------------------------------
                0.00    0.00       8/16          conntrack_main_struct::conntrack_main_struct(conntrack_main_struct const&) [142]
                0.00    0.00       8/16          void std::__uninitialized_fill_n<false>::__uninit_fill_n<conntrack_main_struct*, unsigned long, conntrack_main_struct>(conntrack_main_struct*, unsigned long, conntrack_main_struct const&) [203]
[88]     0.0    0.00    0.00      16         std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::_Rb_tree(std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > > const&) [88]
-----------------------------------------------
                0.00    0.00      15/15          traffic_draw_programm() [91]
[89]     0.0    0.00    0.00      15         print_ban_thresholds() [89]
-----------------------------------------------
                0.00    0.00      13/13          traffic_draw_programm() [91]
[90]     0.0    0.00    0.00      13         get_pf_ring_stats() [90]
-----------------------------------------------
                0.00    0.00      13/13          calculation_thread() [235]
[91]     0.0    0.00    0.00      13         traffic_draw_programm() [91]
                0.00    0.00     138/386         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [40]
                0.00    0.00      51/51          print_channel_speed(std::string, direction) [52]
                0.00    0.00      28/28          draw_table(std::map<unsigned int, map_element, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >&, direction, bool, sort_type) [59]
                0.00    0.00      15/15          print_ban_thresholds() [89]
                0.00    0.00      14/23          timeval_subtract(timeval*, timeval*, timeval*) [62]
                0.00    0.00      13/13          get_pf_ring_stats() [90]
-----------------------------------------------
                0.00    0.00      12/12          recalculate_speed_thread_handler() [261]
[92]     0.0    0.00    0.00      12         recalculate_speed() [92]
                0.00    0.00       9/23          timeval_subtract(timeval*, timeval*, timeval*) [62]
-----------------------------------------------
                0.00    0.00       1/9           get_cidr_mask_from_network_as_string(std::string) [141]
                0.00    0.00       8/9           load_configuration_file() [139]
[93]     0.0    0.00    0.00       9         convert_string_to_integer(std::string) [93]
-----------------------------------------------
                0.00    0.00       8/8           boost::detail::thread_data_base::thread_data_base() [105]
[94]     0.0    0.00    0.00       8         boost::condition_variable::condition_variable() [94]
-----------------------------------------------
                0.00    0.00       8/8           subnet_vectors_allocator(_prefix_t*, void*) [140]
[95]     0.0    0.00    0.00       8         std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::operator=(std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > > const&) [95]
                0.00    0.00       8/34          std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::_M_erase(std::_Rb_tree_node<std::pair<unsigned long const, conntrack_key_struct> >*) [57]
-----------------------------------------------
                0.00    0.00       5/5           _GLOBAL__sub_I_work_on_interfaces [129]
[96]     0.0    0.00    0.00       5         boost::mutex::mutex() [96]
-----------------------------------------------
                0.00    0.00       5/5           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_all_states() [174]
[97]     0.0    0.00    0.00       5         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_set_repeat() [97]
                0.00    0.00       5/5           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::push_single_repeat(unsigned long, boost::re_detail::re_repeat const*, char const*, int) [98]
-----------------------------------------------
                0.00    0.00       5/5           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_set_repeat() [97]
[98]     0.0    0.00    0.00       5         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::push_single_repeat(unsigned long, boost::re_detail::re_repeat const*, char const*, int) [98]
-----------------------------------------------
                0.00    0.00       5/5           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind(bool) [177]
[99]     0.0    0.00    0.00       5         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_greedy_single_repeat(bool) [99]
-----------------------------------------------
                0.00    0.00       1/5           subnet_vectors_allocator(_prefix_t*, void*) [140]
                0.00    0.00       1/5           load_our_networks_list() [138]
                0.00    0.00       3/5           zc_main_loop(char const*) [131]
[100]    0.0    0.00    0.00       5         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <unsigned int>(unsigned int const&) [100]
-----------------------------------------------
                0.00    0.00       4/4           boost::thread::thread<void (*)()>(void (*)(), boost::disable_if<boost::is_convertible<void (*&)(), boost::detail::thread_move_t<void (*)()> >, boost::thread::dummy*>::type) [106]
[101]    0.0    0.00    0.00       4         boost::shared_ptr<boost::detail::thread_data_base>::shared_ptr<boost::detail::thread_data<void (*)()> >(boost::detail::thread_data<void (*)()>*) [101]
                0.00    0.00       4/4           boost::detail::shared_count::shared_count<boost::detail::thread_data<void (*)()> >(boost::detail::thread_data<void (*)()>*) [103]
                0.00    0.00       4/4           void boost::enable_shared_from_this<boost::detail::thread_data_base>::_internal_accept_owner<boost::detail::thread_data_base, boost::detail::thread_data<void (*)()> >(boost::shared_ptr<boost::detail::thread_data_base> const*, boost::detail::thread_data<void (*)()>*) const [109]
-----------------------------------------------
                0.00    0.00       4/4           void boost::enable_shared_from_this<boost::detail::thread_data_base>::_internal_accept_owner<boost::detail::thread_data_base, boost::detail::thread_data<void (*)()> >(boost::shared_ptr<boost::detail::thread_data_base> const*, boost::detail::thread_data<void (*)()>*) const [109]
[102]    0.0    0.00    0.00       4         boost::detail::weak_count::operator=(boost::detail::shared_count const&) [102]
-----------------------------------------------
                0.00    0.00       4/4           boost::shared_ptr<boost::detail::thread_data_base>::shared_ptr<boost::detail::thread_data<void (*)()> >(boost::detail::thread_data<void (*)()>*) [101]
[103]    0.0    0.00    0.00       4         boost::detail::shared_count::shared_count<boost::detail::thread_data<void (*)()> >(boost::detail::thread_data<void (*)()>*) [103]
-----------------------------------------------
                0.00    0.00       4/4           void boost::enable_shared_from_this<boost::detail::thread_data_base>::_internal_accept_owner<boost::detail::thread_data_base, boost::detail::thread_data<void (*)()> >(boost::shared_ptr<boost::detail::thread_data_base> const*, boost::detail::thread_data<void (*)()>*) const [109]
[104]    0.0    0.00    0.00       4         boost::detail::sp_counted_base::release() [104]
-----------------------------------------------
                0.00    0.00       4/4           boost::thread::thread<void (*)()>(void (*)(), boost::disable_if<boost::is_convertible<void (*&)(), boost::detail::thread_move_t<void (*)()> >, boost::thread::dummy*>::type) [106]
[105]    0.0    0.00    0.00       4         boost::detail::thread_data_base::thread_data_base() [105]
                0.00    0.00       8/8           boost::condition_variable::condition_variable() [94]
-----------------------------------------------
                0.00    0.00       4/4           main [28]
[106]    0.0    0.00    0.00       4         boost::thread::thread<void (*)()>(void (*)(), boost::disable_if<boost::is_convertible<void (*&)(), boost::detail::thread_move_t<void (*)()> >, boost::thread::dummy*>::type) [106]
                0.00    0.00       4/4           boost::detail::thread_data_base::thread_data_base() [105]
                0.00    0.00       4/4           boost::shared_ptr<boost::detail::thread_data_base>::shared_ptr<boost::detail::thread_data<void (*)()> >(boost::detail::thread_data<void (*)()>*) [101]
-----------------------------------------------
                0.00    0.00       2/4           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_alloc_>() [157]
                0.00    0.00       2/4           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_exception_>() [158]
[107]    0.0    0.00    0.00       4         boost::exception::~exception() [107]
-----------------------------------------------
                0.00    0.00       4/4           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_all_states() [174]
[108]    0.0    0.00    0.00       4         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_literal() [108]
-----------------------------------------------
                0.00    0.00       4/4           boost::shared_ptr<boost::detail::thread_data_base>::shared_ptr<boost::detail::thread_data<void (*)()> >(boost::detail::thread_data<void (*)()>*) [101]
[109]    0.0    0.00    0.00       4         void boost::enable_shared_from_this<boost::detail::thread_data_base>::_internal_accept_owner<boost::detail::thread_data_base, boost::detail::thread_data<void (*)()> >(boost::shared_ptr<boost::detail::thread_data_base> const*, boost::detail::thread_data<void (*)()>*) const [109]
                0.00    0.00       4/4           boost::detail::weak_count::operator=(boost::detail::shared_count const&) [102]
                0.00    0.00       4/4           boost::detail::sp_counted_base::release() [104]
-----------------------------------------------
                0.00    0.00       3/3           load_our_networks_list() [138]
[110]    0.0    0.00    0.00       3         file_exists(std::string) [110]
-----------------------------------------------
                0.00    0.00       3/3           zc_packet_consumer_thread(void*) [1]
[111]    0.0    0.00    0.00       3         bind2core(int) [111]
-----------------------------------------------
                0.00    0.00       1/3           std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::operator=(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&) [206]
                0.00    0.00       2/3           std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::vector(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&) [125]
[112]    0.0    0.00    0.00       3         conntrack_main_struct* std::__uninitialized_copy<false>::__uninit_copy<__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*>(__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, __gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*) [112]
                0.00    0.00       1/1           conntrack_main_struct::conntrack_main_struct(conntrack_main_struct const&) [142]
-----------------------------------------------
                0.00    0.00       3/3           subnet_vectors_allocator(_prefix_t*, void*) [140]
[113]    0.0    0.00    0.00       3         std::map<unsigned long, std::vector<map_element, std::allocator<map_element> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::operator[](unsigned long const&) [113]
                0.00    0.00       1/2           std::vector<map_element, std::allocator<map_element> >::vector(std::vector<map_element, std::allocator<map_element> > const&) [124]
                0.00    0.00       1/1           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&) [216]
-----------------------------------------------
                0.00    0.00       3/3           subnet_vectors_allocator(_prefix_t*, void*) [140]
[114]    0.0    0.00    0.00       3         std::map<unsigned long, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::operator[](unsigned long const&) [114]
                0.00    0.00       2/2           std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::~vector() [126]
                0.00    0.00       1/2           std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::vector(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&) [125]
                0.00    0.00       1/1           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&) [219]
-----------------------------------------------
                0.00    0.00       2/2           load_our_networks_list() [138]
[115]    0.0    0.00    0.00       2         convert_ip_as_string_to_uint(std::string) [115]
-----------------------------------------------
                0.00    0.00       2/2           subnet_vectors_allocator(_prefix_t*, void*) [140]
[116]    0.0    0.00    0.00       2         conntrack_main_struct::conntrack_main_struct() [116]
-----------------------------------------------
                0.00    0.00       2/2           subnet_vectors_allocator(_prefix_t*, void*) [140]
[117]    0.0    0.00    0.00       2         conntrack_main_struct::~conntrack_main_struct() [117]
                0.00    0.00      14/34          std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::_M_erase(std::_Rb_tree_node<std::pair<unsigned long const, conntrack_key_struct> >*) [57]
-----------------------------------------------
                0.00    0.00       1/2           boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>::clone_impl(boost::exception_detail::bad_alloc_ const&) [153]
                0.00    0.00       1/2           boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>::clone_impl(boost::exception_detail::bad_exception_ const&) [155]
[118]    0.0    0.00    0.00       2         boost::exception_detail::copy_boost_exception(boost::exception*, boost::exception const*) [118]
-----------------------------------------------
                0.00    0.00       1/2           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_alloc_>() [157]
                0.00    0.00       1/2           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_exception_>() [158]
[119]    0.0    0.00    0.00       2         boost::detail::shared_count::~shared_count() [119]
-----------------------------------------------
                0.00    0.00       2/2           load_our_networks_list() [138]
[120]    0.0    0.00    0.00       2         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [11]>(char const (&) [11]) [120]
-----------------------------------------------
                0.00    0.00       1/2           zc_main_loop(char const*) [131]
                0.00    0.00       1/2           load_our_networks_list() [138]
[121]    0.0    0.00    0.00       2         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [15]>(char const (&) [15]) [121]
-----------------------------------------------
                0.00    0.00       1/2           zc_main_loop(char const*) [131]
                0.00    0.00       1/2           load_our_networks_list() [138]
[122]    0.0    0.00    0.00       2         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [29]>(char const (&) [29]) [122]
-----------------------------------------------
                0.00    0.00       2/2           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_imp() [178]
[123]    0.0    0.00    0.00       2         boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::operator[](int) const [123]
-----------------------------------------------
                0.00    0.00       1/2           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&) [214]
                0.00    0.00       1/2           std::map<unsigned long, std::vector<map_element, std::allocator<map_element> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::operator[](unsigned long const&) [113]
[124]    0.0    0.00    0.00       2         std::vector<map_element, std::allocator<map_element> >::vector(std::vector<map_element, std::allocator<map_element> > const&) [124]
-----------------------------------------------
                0.00    0.00       1/2           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&) [217]
                0.00    0.00       1/2           std::map<unsigned long, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::operator[](unsigned long const&) [114]
[125]    0.0    0.00    0.00       2         std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::vector(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&) [125]
                0.00    0.00       2/3           conntrack_main_struct* std::__uninitialized_copy<false>::__uninit_copy<__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*>(__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, __gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*) [112]
-----------------------------------------------
                0.00    0.00       2/2           std::map<unsigned long, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::operator[](unsigned long const&) [114]
[126]    0.0    0.00    0.00       2         std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::~vector() [126]
-----------------------------------------------
                0.00    0.00       2/2           std::_Rb_tree<unsigned int, std::pair<unsigned int const, map_element>, std::_Select1st<std::pair<unsigned int const, map_element> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >::_M_insert_unique(std::pair<unsigned int const, map_element> const&) [213]
[127]    0.0    0.00    0.00       2         std::_Rb_tree<unsigned int, std::pair<unsigned int const, map_element>, std::_Select1st<std::pair<unsigned int const, map_element> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned int const, map_element> const&) [127]
-----------------------------------------------
                0.00    0.00       1/1           __libc_csu_init [741]
[128]    0.0    0.00    0.00       1         _GLOBAL__sub_I_process_func_ptr [128]
-----------------------------------------------
                0.00    0.00       1/1           __libc_csu_init [741]
[129]    0.0    0.00    0.00       1         _GLOBAL__sub_I_work_on_interfaces [129]
                0.00    0.00       5/5           boost::mutex::mutex() [96]
                0.00    0.00       1/1           boost::basic_regex<char, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::basic_regex(char const*, unsigned int) [147]
                0.00    0.00       1/1           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_alloc_>() [157]
                0.00    0.00       1/1           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_exception_>() [158]
-----------------------------------------------
                0.00    0.00       1/1           main [28]
[130]    0.0    0.00    0.00       1         init_logging() [130]
                0.00    0.00       2/386         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [40]
-----------------------------------------------
                0.00    0.00       1/1           main_packet_process_task() [250]
[131]    0.0    0.00    0.00       1         zc_main_loop(char const*) [131]
                0.00    0.00       3/5           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <unsigned int>(unsigned int const&) [100]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [10]>(char const (&) [10]) [181]
                0.00    0.00       1/2           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [29]>(char const (&) [29]) [122]
                0.00    0.00       1/2           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [15]>(char const (&) [15]) [121]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [16]>(char const (&) [16]) [182]
                0.00    0.00       1/1           max_packet_len(char const*) [134]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [36]>(char const (&) [36]) [189]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [41]>(char const (&) [41]) [191]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [32]>(char const (&) [32]) [188]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [9]>(char const (&) [9]) [196]
-----------------------------------------------
                0.00    0.00       1/1           main [28]
[132]    0.0    0.00    0.00       1         folder_exists(std::string) [132]
-----------------------------------------------
                0.00    0.00       1/1           load_our_networks_list() [138]
[133]    0.0    0.00    0.00       1         is_cidr_subnet(char const*) [133]
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_imp() [178]
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::perl_matcher(char const*, char const*, boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >&, boost::basic_regex<char, boost::regex_traits<char, boost::cpp_regex_traits<char> > > const&, boost::regex_constants::_match_flags, char const*) [179]
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::~perl_matcher() [180]
                0.00    0.00       1/1           boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::~match_results() [152]
-----------------------------------------------
                0.00    0.00       1/1           zc_main_loop(char const*) [131]
[134]    0.0    0.00    0.00       1         max_packet_len(char const*) [134]
-----------------------------------------------
                0.00    0.00       1/1           main [28]
[135]    0.0    0.00    0.00       1         signal_handler(int) [135]
-----------------------------------------------
                0.00    0.00       1/1           main [28]
[136]    0.0    0.00    0.00       1         enable_core_dumps() [136]
-----------------------------------------------
                0.00    0.00       1/1           load_our_networks_list() [138]
[137]    0.0    0.00    0.00       1         zeroify_all_counters() [137]
-----------------------------------------------
                0.00    0.00       1/1           main [28]
[138]    0.0    0.00    0.00       1         load_our_networks_list() [138]
                0.00    0.00       7/386         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [40]
                0.00    0.00       3/3           file_exists(std::string) [110]
                0.00    0.00       2/2           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [11]>(char const (&) [11]) [120]
                0.00    0.00       2/2           convert_ip_as_string_to_uint(std::string) [115]
                0.00    0.00       1/23          read_file_to_vector(std::string) [63]
                0.00    0.00       1/1           void std::vector<std::string, std::allocator<std::string> >::_M_range_insert<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > > >(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::forward_iterator_tag) [208]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <unsigned long>(unsigned long const&) [198]
                0.00    0.00       1/2           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [29]>(char const (&) [29]) [122]
                0.00    0.00       1/1           std::vector<std::string, std::allocator<std::string> >::~vector() [210]
                0.00    0.00       1/1           is_cidr_subnet(char const*) [133]
                0.00    0.00       1/1           get_cidr_mask_from_network_as_string(std::string) [141]
                0.00    0.00       1/1           make_and_lookup [16]
                0.00    0.00       1/1           patricia_process [19]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [40]>(char const (&) [40]) [190]
                0.00    0.00       1/1           zeroify_all_counters() [137]
                0.00    0.00       1/2           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [15]>(char const (&) [15]) [121]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [43]>(char const (&) [43]) [192]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [63]>(char const (&) [63]) [193]
                0.00    0.00       1/5           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <unsigned int>(unsigned int const&) [100]
                0.00    0.00       1/72          void std::_Destroy_aux<false>::__destroy<std::string*>(std::string*, std::string*) [47]
-----------------------------------------------
                0.00    0.00       1/1           main [28]
[139]    0.0    0.00    0.00       1         load_configuration_file() [139]
                0.00    0.00     189/198         boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manage(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type) [41]
                0.00    0.00      61/386         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [40]
                0.00    0.00      21/22          void std::__introsort_loop<char*, long>(char*, char*, long) [76]
                0.00    0.00      21/22          void std::__insertion_sort<char*>(char*, char*) [75]
                0.00    0.00      21/22          void std::__final_insertion_sort<char*>(char*, char*) [77]
                0.00    0.00      21/22          boost::iterator_range<boost::range_iterator<std::string>::type> boost::as_literal<std::string>(std::string&) [64]
                0.00    0.00      21/22          boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::split_iterator<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [68]
                0.00    0.00      21/23          read_file_to_vector(std::string) [63]
                0.00    0.00      21/72          void std::_Destroy_aux<false>::__destroy<std::string*>(std::string*, std::string*) [47]
                0.00    0.00      21/86          exec_with_stdin_params(std::string, std::string) [46]
                0.00    0.00      21/21          std::pair<std::string const, std::string>::pair(std::string const&, std::string const&) [78]
                0.00    0.00      21/21          std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<std::string const, std::string> >, std::pair<std::string const, std::string> const&) [81]
                0.00    0.00      21/21          std::pair<std::string const, std::string>::~pair() [79]
                0.00    0.00      18/18          std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::find(std::string const&) const [86]
                0.00    0.00      18/18          std::map<std::string, std::string, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::operator[](std::string const&) [87]
                0.00    0.00       8/9           convert_string_to_integer(std::string) [93]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [76]>(char const (&) [76]) [195]
                0.00    0.00       1/1           std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_erase(std::_Rb_tree_node<std::pair<std::string const, std::string> >*) [212]
-----------------------------------------------
                0.00    0.00       1/1           patricia_process [19]
[140]    0.0    0.00    0.00       1         subnet_vectors_allocator(_prefix_t*, void*) [140]
                0.00    0.00      10/34          std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::_M_erase(std::_Rb_tree_node<std::pair<unsigned long const, conntrack_key_struct> >*) [57]
                0.00    0.00       8/8           std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::operator=(std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > > const&) [95]
                0.00    0.00       3/3           std::map<unsigned long, std::vector<map_element, std::allocator<map_element> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::operator[](unsigned long const&) [113]
                0.00    0.00       3/3           std::map<unsigned long, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::operator[](unsigned long const&) [114]
                0.00    0.00       2/2           conntrack_main_struct::conntrack_main_struct() [116]
                0.00    0.00       2/2           conntrack_main_struct::~conntrack_main_struct() [117]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [17]>(char const (&) [17]) [183]
                0.00    0.00       1/1           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [21]>(char const (&) [21]) [184]
                0.00    0.00       1/5           log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <unsigned int>(unsigned int const&) [100]
                0.00    0.00       1/1           std::vector<map_element, std::allocator<map_element> >::operator=(std::vector<map_element, std::allocator<map_element> > const&) [204]
                0.00    0.00       1/1           std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::vector(unsigned long, conntrack_main_struct const&, std::allocator<conntrack_main_struct> const&) [205]
                0.00    0.00       1/1           std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::operator=(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&) [206]
-----------------------------------------------
                0.00    0.00       1/1           load_our_networks_list() [138]
[141]    0.0    0.00    0.00       1         get_cidr_mask_from_network_as_string(std::string) [141]
                0.00    0.00       1/22          void std::__insertion_sort<char*>(char*, char*) [75]
                0.00    0.00       1/22          void std::__final_insertion_sort<char*>(char*, char*) [77]
                0.00    0.00       1/1           boost::algorithm::detail::is_any_ofF<char>::is_any_ofF<boost::iterator_range<char const*> >(boost::iterator_range<char const*> const&) [166]
                0.00    0.00       1/1           std::vector<std::string, std::allocator<std::string> >& boost::algorithm::split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::is_any_ofF<char> >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::is_any_ofF<char>, boost::algorithm::token_compress_mode_type) [165]
                0.00    0.00       1/72          void std::_Destroy_aux<false>::__destroy<std::string*>(std::string*, std::string*) [47]
                0.00    0.00       1/9           convert_string_to_integer(std::string) [93]
-----------------------------------------------
                0.00    0.00       1/1           conntrack_main_struct* std::__uninitialized_copy<false>::__uninit_copy<__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*>(__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, __gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*) [112]
[142]    0.0    0.00    0.00       1         conntrack_main_struct::conntrack_main_struct(conntrack_main_struct const&) [142]
                0.00    0.00       8/16          std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::_Rb_tree(std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > > const&) [88]
-----------------------------------------------
                0.00    0.00       1/1           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_alloc_>() [157]
[143]    0.0    0.00    0.00       1         boost::shared_ptr<boost::exception_detail::clone_base const>::shared_ptr<boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>*) [143]
-----------------------------------------------
                0.00    0.00       1/1           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_exception_>() [158]
[144]    0.0    0.00    0.00       1         boost::shared_ptr<boost::exception_detail::clone_base const>::shared_ptr<boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>*) [144]
-----------------------------------------------
                0.00    0.00       1/1           boost::thread::thread(boost::detail::thread_move_t<boost::thread>) [161]
[145]    0.0    0.00    0.00       1         boost::shared_ptr<boost::detail::thread_data_base>::operator=(boost::shared_ptr<boost::detail::thread_data_base> const&) [145]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_imp() [178]
[146]    0.0    0.00    0.00       1         boost::shared_ptr<boost::re_detail::named_subexpressions>::operator=(boost::shared_ptr<boost::re_detail::named_subexpressions> const&) [146]
-----------------------------------------------
                0.00    0.00       1/1           _GLOBAL__sub_I_work_on_interfaces [129]
[147]    0.0    0.00    0.00       1         boost::basic_regex<char, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::basic_regex(char const*, unsigned int) [147]
-----------------------------------------------
                0.00    0.00       1/1           calculation_thread() [235]
[148]    0.0    0.00    0.00       1         void boost::this_thread::sleep<boost::date_time::subsecond_duration<boost::posix_time::time_duration, 1000l> >(boost::date_time::subsecond_duration<boost::posix_time::time_duration, 1000l> const&) [148]
                0.00    0.00       1/1           boost::date_time::microsec_clock<boost::posix_time::ptime>::create_time(tm* (*)(long const*, tm*)) [167]
                0.00    0.00       1/34          boost::date_time::counted_time_system<boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config> >::add_time_duration(boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config> const&, boost::posix_time::time_duration) [56]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_match() [170]
[149]    0.0    0.00    0.00       1         boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_second(char const*) [149]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_imp() [178]
[150]    0.0    0.00    0.00       1         boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_size(unsigned long, char const*, char const*) [150]
                0.00    0.00       1/1           std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > >::_M_fill_insert(__gnu_cxx::__normal_iterator<boost::sub_match<char const*>*, std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > > >, unsigned long, boost::sub_match<char const*> const&) [207]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_prefix() [171]
[151]    0.0    0.00    0.00       1         boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_first(char const*) [151]
-----------------------------------------------
                0.00    0.00       1/1           is_cidr_subnet(char const*) [133]
[152]    0.0    0.00    0.00       1         boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::~match_results() [152]
-----------------------------------------------
                0.00    0.00       1/1           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_alloc_>() [157]
[153]    0.0    0.00    0.00       1         boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>::clone_impl(boost::exception_detail::bad_alloc_ const&) [153]
                0.00    0.00       1/2           boost::exception_detail::copy_boost_exception(boost::exception*, boost::exception const*) [118]
-----------------------------------------------
                0.00    0.00       1/1           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_alloc_>() [157]
[154]    0.0    0.00    0.00       1         boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>::clone_impl(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> const&) [154]
-----------------------------------------------
                0.00    0.00       1/1           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_exception_>() [158]
[155]    0.0    0.00    0.00       1         boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>::clone_impl(boost::exception_detail::bad_exception_ const&) [155]
                0.00    0.00       1/2           boost::exception_detail::copy_boost_exception(boost::exception*, boost::exception const*) [118]
-----------------------------------------------
                0.00    0.00       1/1           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_exception_>() [158]
[156]    0.0    0.00    0.00       1         boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>::clone_impl(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> const&) [156]
-----------------------------------------------
                0.00    0.00       1/1           _GLOBAL__sub_I_work_on_interfaces [129]
[157]    0.0    0.00    0.00       1         boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_alloc_>() [157]
                0.00    0.00       2/4           boost::exception::~exception() [107]
                0.00    0.00       1/1           boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>::clone_impl(boost::exception_detail::bad_alloc_ const&) [153]
                0.00    0.00       1/1           boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>::clone_impl(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> const&) [154]
                0.00    0.00       1/1           boost::detail::shared_count::shared_count<boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>*) [159]
                0.00    0.00       1/1           boost::shared_ptr<boost::exception_detail::clone_base const>::shared_ptr<boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>*) [143]
                0.00    0.00       1/2           boost::detail::shared_count::~shared_count() [119]
-----------------------------------------------
                0.00    0.00       1/1           _GLOBAL__sub_I_work_on_interfaces [129]
[158]    0.0    0.00    0.00       1         boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_exception_>() [158]
                0.00    0.00       2/4           boost::exception::~exception() [107]
                0.00    0.00       1/1           boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>::clone_impl(boost::exception_detail::bad_exception_ const&) [155]
                0.00    0.00       1/1           boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>::clone_impl(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> const&) [156]
                0.00    0.00       1/1           boost::detail::shared_count::shared_count<boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>*) [160]
                0.00    0.00       1/1           boost::shared_ptr<boost::exception_detail::clone_base const>::shared_ptr<boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>*) [144]
                0.00    0.00       1/2           boost::detail::shared_count::~shared_count() [119]
-----------------------------------------------
                0.00    0.00       1/1           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_alloc_>() [157]
[159]    0.0    0.00    0.00       1         boost::detail::shared_count::shared_count<boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>*) [159]
-----------------------------------------------
                0.00    0.00       1/1           boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_exception_>() [158]
[160]    0.0    0.00    0.00       1         boost::detail::shared_count::shared_count<boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>*) [160]
-----------------------------------------------
                0.00    0.00       1/1           boost::thread::operator=(boost::detail::thread_move_t<boost::thread>) [162]
[161]    0.0    0.00    0.00       1         boost::thread::thread(boost::detail::thread_move_t<boost::thread>) [161]
                0.00    0.00       1/1           boost::shared_ptr<boost::detail::thread_data_base>::operator=(boost::shared_ptr<boost::detail::thread_data_base> const&) [145]
-----------------------------------------------
                0.00    0.00       1/1           main [28]
[162]    0.0    0.00    0.00       1         boost::thread::operator=(boost::detail::thread_move_t<boost::thread>) [162]
                0.00    0.00       1/1           boost::thread::thread(boost::detail::thread_move_t<boost::thread>) [161]
-----------------------------------------------
                0.00    0.00       1/1           std::vector<std::string, std::allocator<std::string> >& boost::algorithm::split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::is_any_ofF<char> >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::is_any_ofF<char>, boost::algorithm::token_compress_mode_type) [165]
[163]    0.0    0.00    0.00       1         std::vector<std::string, std::allocator<std::string> >& boost::algorithm::iter_split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [163]
                0.00    0.00       5/198         boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manage(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type) [41]
                0.00    0.00       1/22          boost::iterator_range<boost::range_iterator<std::string>::type> boost::as_literal<std::string>(std::string&) [64]
                0.00    0.00       1/22          boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::split_iterator<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [68]
                0.00    0.00       1/1           std::vector<std::string, std::allocator<std::string> >::vector<boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default> >(boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, std::allocator<std::string> const&) [209]
                0.00    0.00       1/72          void std::_Destroy_aux<false>::__destroy<std::string*>(std::string*, std::string*) [47]
-----------------------------------------------
                0.00    0.00       1/1           std::vector<std::string, std::allocator<std::string> >& boost::algorithm::split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::is_any_ofF<char> >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::is_any_ofF<char>, boost::algorithm::token_compress_mode_type) [165]
[164]    0.0    0.00    0.00       1         boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > boost::algorithm::token_finder<boost::algorithm::detail::is_any_ofF<char> >(boost::algorithm::detail::is_any_ofF<char>, boost::algorithm::token_compress_mode_type) [164]
-----------------------------------------------
                0.00    0.00       1/1           get_cidr_mask_from_network_as_string(std::string) [141]
[165]    0.0    0.00    0.00       1         std::vector<std::string, std::allocator<std::string> >& boost::algorithm::split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::is_any_ofF<char> >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::is_any_ofF<char>, boost::algorithm::token_compress_mode_type) [165]
                0.00    0.00       1/1           boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > boost::algorithm::token_finder<boost::algorithm::detail::is_any_ofF<char> >(boost::algorithm::detail::is_any_ofF<char>, boost::algorithm::token_compress_mode_type) [164]
                0.00    0.00       1/1           std::vector<std::string, std::allocator<std::string> >& boost::algorithm::iter_split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [163]
-----------------------------------------------
                0.00    0.00       1/1           get_cidr_mask_from_network_as_string(std::string) [141]
[166]    0.0    0.00    0.00       1         boost::algorithm::detail::is_any_ofF<char>::is_any_ofF<boost::iterator_range<char const*> >(boost::iterator_range<char const*> const&) [166]
                0.00    0.00       1/22          void std::__introsort_loop<char*, long>(char*, char*, long) [76]
-----------------------------------------------
                0.00    0.00       1/1           void boost::this_thread::sleep<boost::date_time::subsecond_duration<boost::posix_time::time_duration, 1000l> >(boost::date_time::subsecond_duration<boost::posix_time::time_duration, 1000l> const&) [148]
[167]    0.0    0.00    0.00       1         boost::date_time::microsec_clock<boost::posix_time::ptime>::create_time(tm* (*)(long const*, tm*)) [167]
                0.00    0.00       1/1           boost::date_time::c_time::gmtime(long const*, tm*) [168]
                0.00    0.00       1/1           boost::gregorian::date::date(boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day) [169]
                0.00    0.00       1/26          boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config>::counted_time_rep(boost::gregorian::date const&, boost::posix_time::time_duration const&) [60]
-----------------------------------------------
                0.00    0.00       1/1           boost::date_time::microsec_clock<boost::posix_time::ptime>::create_time(tm* (*)(long const*, tm*)) [167]
[168]    0.0    0.00    0.00       1         boost::date_time::c_time::gmtime(long const*, tm*) [168]
-----------------------------------------------
                0.00    0.00       1/1           boost::date_time::microsec_clock<boost::posix_time::ptime>::create_time(tm* (*)(long const*, tm*)) [167]
[169]    0.0    0.00    0.00       1         boost::gregorian::date::date(boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day) [169]
                0.00    0.00       1/20          boost::date_time::gregorian_calendar_base<boost::date_time::year_month_day_base<boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day>, unsigned int>::day_number(boost::date_time::year_month_day_base<boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day> const&) [82]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_all_states() [174]
[170]    0.0    0.00    0.00       1         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_match() [170]
                0.00    0.00       1/1           boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_second(char const*) [149]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_imp() [178]
[171]    0.0    0.00    0.00       1         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_prefix() [171]
                0.00    0.00       1/1           boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_first(char const*) [151]
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_all_states() [174]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_all_states() [174]
[172]    0.0    0.00    0.00       1         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_end_line() [172]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_all_states() [174]
[173]    0.0    0.00    0.00       1         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_startmark() [173]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_prefix() [171]
[174]    0.0    0.00    0.00       1         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_all_states() [174]
                0.00    0.00       5/5           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_set_repeat() [97]
                0.00    0.00       4/4           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_literal() [108]
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_match() [170]
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_end_line() [172]
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_start_line() [175]
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_startmark() [173]
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind(bool) [177]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_all_states() [174]
[175]    0.0    0.00    0.00       1         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_start_line() [175]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind(bool) [177]
[176]    0.0    0.00    0.00       1         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_recursion_stopper(bool) [176]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_all_states() [174]
[177]    0.0    0.00    0.00       1         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind(bool) [177]
                0.00    0.00       5/5           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_greedy_single_repeat(bool) [99]
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_recursion_stopper(bool) [176]
-----------------------------------------------
                0.00    0.00       1/1           is_cidr_subnet(char const*) [133]
[178]    0.0    0.00    0.00       1         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_imp() [178]
                0.00    0.00       2/2           boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::operator[](int) const [123]
                0.00    0.00       1/1           boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_size(unsigned long, char const*, char const*) [150]
                0.00    0.00       1/1           boost::shared_ptr<boost::re_detail::named_subexpressions>::operator=(boost::shared_ptr<boost::re_detail::named_subexpressions> const&) [146]
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_prefix() [171]
-----------------------------------------------
                0.00    0.00       1/1           is_cidr_subnet(char const*) [133]
[179]    0.0    0.00    0.00       1         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::perl_matcher(char const*, char const*, boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >&, boost::basic_regex<char, boost::regex_traits<char, boost::cpp_regex_traits<char> > > const&, boost::regex_constants::_match_flags, char const*) [179]
-----------------------------------------------
                0.00    0.00       1/1           is_cidr_subnet(char const*) [133]
[180]    0.0    0.00    0.00       1         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::~perl_matcher() [180]
                0.00    0.00       1/1           void std::_Destroy_aux<false>::__destroy<boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*>(boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*, boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*) [201]
-----------------------------------------------
                0.00    0.00       1/1           zc_main_loop(char const*) [131]
[181]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [10]>(char const (&) [10]) [181]
-----------------------------------------------
                0.00    0.00       1/1           zc_main_loop(char const*) [131]
[182]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [16]>(char const (&) [16]) [182]
-----------------------------------------------
                0.00    0.00       1/1           subnet_vectors_allocator(_prefix_t*, void*) [140]
[183]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [17]>(char const (&) [17]) [183]
-----------------------------------------------
                0.00    0.00       1/1           subnet_vectors_allocator(_prefix_t*, void*) [140]
[184]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [21]>(char const (&) [21]) [184]
-----------------------------------------------
                0.00    0.00       1/1           main [28]
[185]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [23]>(char const (&) [23]) [185]
-----------------------------------------------
                0.00    0.00       1/1           main [28]
[186]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [24]>(char const (&) [24]) [186]
-----------------------------------------------
                0.00    0.00       1/1           cleanup_ban_list() [231]
[187]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [27]>(char const (&) [27]) [187]
-----------------------------------------------
                0.00    0.00       1/1           zc_main_loop(char const*) [131]
[188]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [32]>(char const (&) [32]) [188]
-----------------------------------------------
                0.00    0.00       1/1           zc_main_loop(char const*) [131]
[189]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [36]>(char const (&) [36]) [189]
-----------------------------------------------
                0.00    0.00       1/1           load_our_networks_list() [138]
[190]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [40]>(char const (&) [40]) [190]
-----------------------------------------------
                0.00    0.00       1/1           zc_main_loop(char const*) [131]
[191]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [41]>(char const (&) [41]) [191]
-----------------------------------------------
                0.00    0.00       1/1           load_our_networks_list() [138]
[192]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [43]>(char const (&) [43]) [192]
-----------------------------------------------
                0.00    0.00       1/1           load_our_networks_list() [138]
[193]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [63]>(char const (&) [63]) [193]
-----------------------------------------------
                0.00    0.00       1/1           main [28]
[194]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [64]>(char const (&) [64]) [194]
-----------------------------------------------
                0.00    0.00       1/1           load_configuration_file() [139]
[195]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [76]>(char const (&) [76]) [195]
-----------------------------------------------
                0.00    0.00       1/1           zc_main_loop(char const*) [131]
[196]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [9]>(char const (&) [9]) [196]
-----------------------------------------------
                0.00    0.00       1/1           main [28]
[197]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <std::string>(std::string const&) [197]
-----------------------------------------------
                0.00    0.00       1/1           load_our_networks_list() [138]
[198]    0.0    0.00    0.00       1         log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <unsigned long>(unsigned long const&) [198]
-----------------------------------------------
                0.00    0.00       1/1           std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > >::_M_fill_insert(__gnu_cxx::__normal_iterator<boost::sub_match<char const*>*, std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > > >, unsigned long, boost::sub_match<char const*> const&) [207]
[199]    0.0    0.00    0.00       1         std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > >::_M_check_len(unsigned long, char const*) const [199]
-----------------------------------------------
                0.00    0.00       1/1           std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::operator=(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&) [206]
[200]    0.0    0.00    0.00       1         void std::_Destroy_aux<false>::__destroy<conntrack_main_struct*>(conntrack_main_struct*, conntrack_main_struct*) [200]
-----------------------------------------------
                0.00    0.00       1/1           boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::~perl_matcher() [180]
[201]    0.0    0.00    0.00       1         void std::_Destroy_aux<false>::__destroy<boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*>(boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*, boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*) [201]
-----------------------------------------------
                0.00    0.00       1/1           void std::vector<std::string, std::allocator<std::string> >::_M_range_insert<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > > >(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::forward_iterator_tag) [208]
[202]    0.0    0.00    0.00       1         std::string* std::__uninitialized_copy<false>::__uninit_copy<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string*>(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string*) [202]
-----------------------------------------------
                0.00    0.00       1/1           std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::vector(unsigned long, conntrack_main_struct const&, std::allocator<conntrack_main_struct> const&) [205]
[203]    0.0    0.00    0.00       1         void std::__uninitialized_fill_n<false>::__uninit_fill_n<conntrack_main_struct*, unsigned long, conntrack_main_struct>(conntrack_main_struct*, unsigned long, conntrack_main_struct const&) [203]
                0.00    0.00       8/16          std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::_Rb_tree(std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > > const&) [88]
-----------------------------------------------
                0.00    0.00       1/1           subnet_vectors_allocator(_prefix_t*, void*) [140]
[204]    0.0    0.00    0.00       1         std::vector<map_element, std::allocator<map_element> >::operator=(std::vector<map_element, std::allocator<map_element> > const&) [204]
-----------------------------------------------
                0.00    0.00       1/1           subnet_vectors_allocator(_prefix_t*, void*) [140]
[205]    0.0    0.00    0.00       1         std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::vector(unsigned long, conntrack_main_struct const&, std::allocator<conntrack_main_struct> const&) [205]
                0.00    0.00       1/1           void std::__uninitialized_fill_n<false>::__uninit_fill_n<conntrack_main_struct*, unsigned long, conntrack_main_struct>(conntrack_main_struct*, unsigned long, conntrack_main_struct const&) [203]
-----------------------------------------------
                0.00    0.00       1/1           subnet_vectors_allocator(_prefix_t*, void*) [140]
[206]    0.0    0.00    0.00       1         std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::operator=(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&) [206]
                0.00    0.00       1/3           conntrack_main_struct* std::__uninitialized_copy<false>::__uninit_copy<__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*>(__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, __gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*) [112]
                0.00    0.00       1/1           void std::_Destroy_aux<false>::__destroy<conntrack_main_struct*>(conntrack_main_struct*, conntrack_main_struct*) [200]
-----------------------------------------------
                0.00    0.00       1/1           boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_size(unsigned long, char const*, char const*) [150]
[207]    0.0    0.00    0.00       1         std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > >::_M_fill_insert(__gnu_cxx::__normal_iterator<boost::sub_match<char const*>*, std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > > >, unsigned long, boost::sub_match<char const*> const&) [207]
                0.00    0.00       1/1           std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > >::_M_check_len(unsigned long, char const*) const [199]
-----------------------------------------------
                0.00    0.00       1/1           load_our_networks_list() [138]
[208]    0.0    0.00    0.00       1         void std::vector<std::string, std::allocator<std::string> >::_M_range_insert<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > > >(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::forward_iterator_tag) [208]
                0.00    0.00       2/94          std::string* std::__uninitialized_copy<false>::__uninit_copy<std::string*, std::string*>(std::string*, std::string*, std::string*) [44]
                0.00    0.00       1/47          std::vector<std::string, std::allocator<std::string> >::_M_check_len(unsigned long, char const*) const [53]
                0.00    0.00       1/86          exec_with_stdin_params(std::string, std::string) [46]
                0.00    0.00       1/1           std::string* std::__uninitialized_copy<false>::__uninit_copy<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string*>(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string*) [202]
                0.00    0.00       1/72          void std::_Destroy_aux<false>::__destroy<std::string*>(std::string*, std::string*) [47]
-----------------------------------------------
                0.00    0.00       1/1           std::vector<std::string, std::allocator<std::string> >& boost::algorithm::iter_split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [163]
[209]    0.0    0.00    0.00       1         std::vector<std::string, std::allocator<std::string> >::vector<boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default> >(boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, std::allocator<std::string> const&) [209]
                0.00    0.00       4/198         boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manage(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type) [41]
                0.00    0.00       1/23          read_file_to_vector(std::string) [63]
-----------------------------------------------
                0.00    0.00       1/1           load_our_networks_list() [138]
[210]    0.0    0.00    0.00       1         std::vector<std::string, std::allocator<std::string> >::~vector() [210]
                0.00    0.00       1/72          void std::_Destroy_aux<false>::__destroy<std::string*>(std::string*, std::string*) [47]
-----------------------------------------------
                0.00    0.00       1/1           std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<std::string const, std::string> >, std::pair<std::string const, std::string> const&) [81]
[211]    0.0    0.00    0.00       1         std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_unique(std::pair<std::string const, std::string> const&) [211]
                0.00    0.00       1/21          std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<std::string const, std::string> const&) [80]
-----------------------------------------------
                                  21             std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_erase(std::_Rb_tree_node<std::pair<std::string const, std::string> >*) [212]
                0.00    0.00       1/1           load_configuration_file() [139]
[212]    0.0    0.00    0.00       1+21      std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_erase(std::_Rb_tree_node<std::pair<std::string const, std::string> >*) [212]
                0.00    0.00      42/386         boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [40]
                                  21             std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_erase(std::_Rb_tree_node<std::pair<std::string const, std::string> >*) [212]
-----------------------------------------------
                0.00    0.00       1/1           std::_Rb_tree<unsigned int, std::pair<unsigned int const, map_element>, std::_Select1st<std::pair<unsigned int const, map_element> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<unsigned int const, map_element> >, std::pair<unsigned int const, map_element> const&) [611]
[213]    0.0    0.00    0.00       1         std::_Rb_tree<unsigned int, std::pair<unsigned int const, map_element>, std::_Select1st<std::pair<unsigned int const, map_element> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >::_M_insert_unique(std::pair<unsigned int const, map_element> const&) [213]
                0.00    0.00       2/2           std::_Rb_tree<unsigned int, std::pair<unsigned int const, map_element>, std::_Select1st<std::pair<unsigned int const, map_element> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned int const, map_element> const&) [127]
-----------------------------------------------
                0.00    0.00       1/1           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_unique(std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&) [215]
[214]    0.0    0.00    0.00       1         std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&) [214]
                0.00    0.00       1/2           std::vector<map_element, std::allocator<map_element> >::vector(std::vector<map_element, std::allocator<map_element> > const&) [124]
-----------------------------------------------
                0.00    0.00       1/1           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&) [216]
[215]    0.0    0.00    0.00       1         std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_unique(std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&) [215]
                0.00    0.00       1/1           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&) [214]
-----------------------------------------------
                0.00    0.00       1/1           std::map<unsigned long, std::vector<map_element, std::allocator<map_element> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::operator[](unsigned long const&) [113]
[216]    0.0    0.00    0.00       1         std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&) [216]
                0.00    0.00       1/1           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_unique(std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&) [215]
-----------------------------------------------
                0.00    0.00       1/1           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_unique(std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&) [218]
[217]    0.0    0.00    0.00       1         std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&) [217]
                0.00    0.00       1/2           std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::vector(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&) [125]
-----------------------------------------------
                0.00    0.00       1/1           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&) [219]
[218]    0.0    0.00    0.00       1         std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_unique(std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&) [218]
                0.00    0.00       1/1           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&) [217]
-----------------------------------------------
                0.00    0.00       1/1           std::map<unsigned long, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::operator[](unsigned long const&) [114]
[219]    0.0    0.00    0.00       1         std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&) [219]
                0.00    0.00       1/1           std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_unique(std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&) [218]
-----------------------------------------------

 This table describes the call tree of the program, and was sorted by
 the total amount of time spent in each function and its children.

 Each entry in this table consists of several lines.  The line with the
 index number at the left hand margin lists the current function.
 The lines above it list the functions that called this function,
 and the lines below it list the functions this one called.
 This line lists:
     index	A unique number given to each element of the table.
		Index numbers are sorted numerically.
		The index number is printed next to every function name so
		it is easier to look up where the function in the table.

     % time	This is the percentage of the `total' time that was spent
		in this function and its children.  Note that due to
		different viewpoints, functions excluded by options, etc,
		these numbers will NOT add up to 100%.

     self	This is the total amount of time spent in this function.

     children	This is the total amount of time propagated into this
		function by its children.

     called	This is the number of times the function was called.
		If the function called itself recursively, the number
		only includes non-recursive calls, and is followed by
		a `+' and the number of recursive calls.

     name	The name of the current function.  The index number is
		printed after it.  If the function is a member of a
		cycle, the cycle number is printed between the
		function's name and the index number.


 For the function's parents, the fields have the following meanings:

     self	This is the amount of time that was propagated directly
		from the function into this parent.

     children	This is the amount of time that was propagated from
		the function's children into this parent.

     called	This is the number of times this parent called the
		function `/' the total number of times the function
		was called.  Recursive calls to the function are not
		included in the number after the `/'.

     name	This is the name of the parent.  The parent's index
		number is printed after it.  If the parent is a
		member of a cycle, the cycle number is printed between
		the name and the index number.

 If the parents of the function cannot be determined, the word
 `<spontaneous>' is printed in the `name' field, and all the other
 fields are blank.

 For the function's children, the fields have the following meanings:

     self	This is the amount of time that was propagated directly
		from the child into the function.

     children	This is the amount of time that was propagated from the
		child's children to the function.

     called	This is the number of times the function called
		this child `/' the total number of times the child
		was called.  Recursive calls by the child are not
		listed in the number after the `/'.

     name	This is the name of the child.  The child's index
		number is printed after it.  If the child is a
		member of a cycle, the cycle number is printed
		between the name and the index number.

 If there are any cycles (circles) in the call graph, there is an
 entry for the cycle-as-a-whole.  This entry shows who called the
 cycle (as parents) and the members of the cycle (as children.)
 The `+' recursive calls entry shows the number of function calls that
 were internal to the cycle, and the calls entry for each member shows,
 for that member, how many times it was called from other members of
 the cycle.



Index by function name

  [11] Deref_Prefix          [119] boost::detail::shared_count::~shared_count() [123] boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::operator[](int) const
  [10] New_Patricia          [104] boost::detail::sp_counted_base::release() [109] void boost::enable_shared_from_this<boost::detail::thread_data_base>::_internal_accept_owner<boost::detail::thread_data_base, boost::detail::thread_data<void (*)()> >(boost::shared_ptr<boost::detail::thread_data_base> const*, boost::detail::thread_data<void (*)()>*) const
  [12] New_Prefix            [105] boost::detail::thread_data_base::thread_data_base() [55] bool boost::algorithm::detail::is_any_ofF<char>::operator()<char>(char) const
  [13] New_Prefix2            [41] boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manage(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type) [49] boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> > boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >::operator()<__gnu_cxx::__normal_iterator<char*, std::string> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) const
  [14] Ref_Prefix             [42] boost::detail::function::functor_manager<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::manager(boost::detail::function::function_buffer const&, boost::detail::function::function_buffer&, boost::detail::function::functor_manager_operation_type, mpl_::bool_<false>) [73] boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::operator()(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) const
 [128] _GLOBAL__sub_I_process_func_ptr (sflow_collector.cpp) [66] boost::detail::function::has_empty_target(...) [199] std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > >::_M_check_len(unsigned long, char const*) const
 [129] _GLOBAL__sub_I_work_on_interfaces (fastnetmon.cpp) [48] boost::detail::function::function_obj_invoker2<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::invoke(boost::detail::function::function_buffer&, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>) [53] std::vector<std::string, std::allocator<std::string> >::_M_check_len(unsigned long, char const*) const
  [59] draw_table(std::map<unsigned int, map_element, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >&, direction, bool, sort_type) [161] boost::thread::thread(boost::detail::thread_move_t<boost::thread>) [86] std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::find(std::string const&) const
 [110] file_exists(std::string) [106] boost::thread::thread<void (*)()>(void (*)(), boost::disable_if<boost::is_convertible<void (*&)(), boost::detail::thread_move_t<void (*)()> >, boost::thread::dummy*>::type) [74] std::_Rb_tree<unsigned int, std::pair<unsigned int const, attack_details>, std::_Select1st<std::pair<unsigned int const, attack_details> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, attack_details> > >::find(unsigned int const&) const
 [130] init_logging()        [162] boost::thread::operator=(boost::detail::thread_move_t<boost::thread>) [200] void std::_Destroy_aux<false>::__destroy<conntrack_main_struct*>(conntrack_main_struct*, conntrack_main_struct*)
 [131] zc_main_loop(char const*) [163] std::vector<std::string, std::allocator<std::string> >& boost::algorithm::iter_split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [201] void std::_Destroy_aux<false>::__destroy<boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*>(boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*, boost::re_detail::recursion_info<boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > > >*)
 [132] folder_exists(std::string) [164] boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > boost::algorithm::token_finder<boost::algorithm::detail::is_any_ofF<char> >(boost::algorithm::detail::is_any_ofF<char>, boost::algorithm::token_compress_mode_type) [47] void std::_Destroy_aux<false>::__destroy<std::string*>(std::string*, std::string*)
 [133] is_cidr_subnet(char const*) [67] boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::increment() [112] conntrack_main_struct* std::__uninitialized_copy<false>::__uninit_copy<__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*>(__gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, __gnu_cxx::__normal_iterator<conntrack_main_struct const*, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, conntrack_main_struct*)
 [134] max_packet_len(char const*) [68] boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >::split_iterator<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [202] std::string* std::__uninitialized_copy<false>::__uninit_copy<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string*>(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string*)
   [3] process_packet(simple_packet&) [165] std::vector<std::string, std::allocator<std::string> >& boost::algorithm::split<std::vector<std::string, std::allocator<std::string> >, std::string, boost::algorithm::detail::is_any_ofF<char> >(std::vector<std::string, std::allocator<std::string> >&, std::string&, boost::algorithm::detail::is_any_ofF<char>, boost::algorithm::token_compress_mode_type) [44] std::string* std::__uninitialized_copy<false>::__uninit_copy<std::string*, std::string*>(std::string*, std::string*, std::string*)
 [135] signal_handler(int)    [69] boost::algorithm::detail::is_any_ofF<char>::is_any_ofF(boost::algorithm::detail::is_any_ofF<char> const&) [203] void std::__uninitialized_fill_n<false>::__uninit_fill_n<conntrack_main_struct*, unsigned long, conntrack_main_struct>(conntrack_main_struct*, unsigned long, conntrack_main_struct const&)
  [62] timeval_subtract(timeval*, timeval*, timeval*) [166] boost::algorithm::detail::is_any_ofF<char>::is_any_ofF<boost::iterator_range<char const*> >(boost::iterator_range<char const*> const&) [87] std::map<std::string, std::string, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::operator[](std::string const&)
 [136] enable_core_dumps()    [43] boost::algorithm::detail::is_any_ofF<char>::~is_any_ofF() [113] std::map<unsigned long, std::vector<map_element, std::allocator<map_element> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::operator[](unsigned long const&)
  [90] get_pf_ring_stats()    [45] boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >::token_finderF(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > const&) [114] std::map<unsigned long, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::operator[](unsigned long const&)
  [92] recalculate_speed()    [70] boost::algorithm::detail::find_iterator_base<__gnu_cxx::__normal_iterator<char*, std::string> >::find_iterator_base<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, int) [78] std::pair<std::string const, std::string>::pair(std::string const&, std::string const&)
  [52] print_channel_speed(std::string, direction) [167] boost::date_time::microsec_clock<boost::posix_time::ptime>::create_time(tm* (*)(long const*, tm*)) [79] std::pair<std::string const, std::string>::~pair()
  [63] read_file_to_vector(std::string) [60] boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config>::counted_time_rep(boost::gregorian::date const&, boost::posix_time::time_duration const&) [124] std::vector<map_element, std::allocator<map_element> >::vector(std::vector<map_element, std::allocator<map_element> > const&)
   [4] get_packet_direction(unsigned int, unsigned int, unsigned long&) [56] boost::date_time::counted_time_system<boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config> >::add_time_duration(boost::date_time::counted_time_rep<boost::posix_time::millisec_posix_time_system_config> const&, boost::posix_time::time_duration) [204] std::vector<map_element, std::allocator<map_element> >::operator=(std::vector<map_element, std::allocator<map_element> > const&)
   [2] parse_packet_pf_ring(pfring_pkthdr const*, unsigned char const*, unsigned char const*) [82] boost::date_time::gregorian_calendar_base<boost::date_time::year_month_day_base<boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day>, unsigned int>::day_number(boost::date_time::year_month_day_base<boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day> const&) [125] std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::vector(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&)
  [89] print_ban_thresholds() [168] boost::date_time::c_time::gmtime(long const*, tm*) [205] std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::vector(unsigned long, conntrack_main_struct const&, std::allocator<conntrack_main_struct> const&)
   [6] rr_distribution_func(pfring_zc_pkt_buff*, void*, void*) [107] boost::exception::~exception() [126] std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::~vector()
 [137] zeroify_all_counters() [71] void boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::assign_to<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >) [206] std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> >::operator=(std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > const&)
  [91] traffic_draw_programm() [72] boost::function2<boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >, __gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string> >::function2<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >(boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> >, boost::enable_if_c<boost::type_traits::ice_not<boost::is_integral<boost::algorithm::detail::token_finderF<boost::algorithm::detail::is_any_ofF<char> > >::value>::value, int>::type) [207] std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > >::_M_fill_insert(__gnu_cxx::__normal_iterator<boost::sub_match<char const*>*, std::vector<boost::sub_match<char const*>, std::allocator<boost::sub_match<char const*> > > >, unsigned long, boost::sub_match<char const*> const&)
  [46] exec_with_stdin_params(std::string, std::string) [169] boost::gregorian::date::date(boost::gregorian::greg_year, boost::gregorian::greg_month, boost::gregorian::greg_day) [54] std::vector<std::string, std::allocator<std::string> >::_M_insert_aux(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::string const&)
 [138] load_our_networks_list() [170] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_match() [208] void std::vector<std::string, std::allocator<std::string> >::_M_range_insert<__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > > >(__gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, __gnu_cxx::__normal_iterator<std::string*, std::vector<std::string, std::allocator<std::string> > >, std::forward_iterator_tag)
 [139] load_configuration_file() [171] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_prefix() [209] std::vector<std::string, std::allocator<std::string> >::vector<boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default> >(boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, boost::transform_iterator<boost::algorithm::detail::copy_iterator_rangeF<std::string, __gnu_cxx::__normal_iterator<char*, std::string> >, boost::algorithm::split_iterator<__gnu_cxx::__normal_iterator<char*, std::string> >, boost::use_default, boost::use_default>, std::allocator<std::string> const&)
 [140] subnet_vectors_allocator(_prefix_t*, void*) [108] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_literal() [210] std::vector<std::string, std::allocator<std::string> >::~vector()
  [93] convert_string_to_integer(std::string) [172] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_end_line() [83] std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > >::reserve(unsigned long)
   [1] zc_packet_consumer_thread(void*) [173] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_startmark() [80] std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<std::string const, std::string> const&)
 [115] convert_ip_as_string_to_uint(std::string) [174] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_all_states() [211] std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_unique(std::pair<std::string const, std::string> const&)
  [58] convert_ip_as_uint_to_string(unsigned int) [97] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_set_repeat() [81] std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<std::string const, std::string> >, std::pair<std::string const, std::string> const&)
 [141] get_cidr_mask_from_network_as_string(std::string) [175] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_start_line() [212] std::_Rb_tree<std::string, std::pair<std::string const, std::string>, std::_Select1st<std::pair<std::string const, std::string> >, std::less<std::string>, std::allocator<std::pair<std::string const, std::string> > >::_M_erase(std::_Rb_tree_node<std::pair<std::string const, std::string> >*)
 [111] bind2core(int)         [98] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::push_single_repeat(unsigned long, boost::re_detail::re_repeat const*, char const*, int) [127] std::_Rb_tree<unsigned int, std::pair<unsigned int const, map_element>, std::_Select1st<std::pair<unsigned int const, map_element> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned int const, map_element> const&)
 [142] conntrack_main_struct::conntrack_main_struct(conntrack_main_struct const&) [40] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_extra_block(bool) [213] std::_Rb_tree<unsigned int, std::pair<unsigned int const, map_element>, std::_Select1st<std::pair<unsigned int const, map_element> >, std::less<unsigned int>, std::allocator<std::pair<unsigned int const, map_element> > >::_M_insert_unique(std::pair<unsigned int const, map_element> const&)
 [116] conntrack_main_struct::conntrack_main_struct() [176] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_recursion_stopper(bool) [57] std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::_M_erase(std::_Rb_tree_node<std::pair<unsigned long const, conntrack_key_struct> >*)
 [117] conntrack_main_struct::~conntrack_main_struct() [99] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind_greedy_single_repeat(bool) [88] std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::_Rb_tree(std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > > const&)
  [64] boost::iterator_range<boost::range_iterator<std::string>::type> boost::as_literal<std::string>(std::string&) [177] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::unwind(bool) [95] std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > >::operator=(std::_Rb_tree<unsigned long, std::pair<unsigned long const, conntrack_key_struct>, std::_Select1st<std::pair<unsigned long const, conntrack_key_struct> >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, conntrack_key_struct> > > const&)
 [143] boost::shared_ptr<boost::exception_detail::clone_base const>::shared_ptr<boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>*) [178] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::match_imp() [214] std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&)
 [144] boost::shared_ptr<boost::exception_detail::clone_base const>::shared_ptr<boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>*) [179] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::perl_matcher(char const*, char const*, boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >&, boost::basic_regex<char, boost::regex_traits<char, boost::cpp_regex_traits<char> > > const&, boost::regex_constants::_match_flags, char const*) [215] std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_unique(std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&)
 [101] boost::shared_ptr<boost::detail::thread_data_base>::shared_ptr<boost::detail::thread_data<void (*)()> >(boost::detail::thread_data<void (*)()>*) [180] boost::re_detail::perl_matcher<char const*, std::allocator<boost::sub_match<char const*> >, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::~perl_matcher() [216] std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > const&)
 [145] boost::shared_ptr<boost::detail::thread_data_base>::operator=(boost::shared_ptr<boost::detail::thread_data_base> const&) [181] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [10]>(char const (&) [10]) [8] std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > >, std::_Select1st<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<map_element, std::allocator<map_element> > > > >::find(unsigned long const&)
 [146] boost::shared_ptr<boost::re_detail::named_subexpressions>::operator=(boost::shared_ptr<boost::re_detail::named_subexpressions> const&) [120] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [11]>(char const (&) [11]) [217] std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&)
 [147] boost::basic_regex<char, boost::regex_traits<char, boost::cpp_regex_traits<char> > >::basic_regex(char const*, unsigned int) [121] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [15]>(char const (&) [15]) [218] std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_unique(std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&)
 [148] void boost::this_thread::sleep<boost::date_time::subsecond_duration<boost::posix_time::time_duration, 1000l> >(boost::date_time::subsecond_duration<boost::posix_time::time_duration, 1000l> const&) [182] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [16]>(char const (&) [16]) [219] std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > >, std::_Select1st<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::less<unsigned long>, std::allocator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > > >::_M_insert_unique_(std::_Rb_tree_const_iterator<std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > >, std::pair<unsigned long const, std::vector<conntrack_main_struct, std::allocator<conntrack_main_struct> > > const&)
 [149] boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_second(char const*) [183] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [17]>(char const (&) [17]) [39] bool std::binary_search<char const*, char>(char const*, char const*, char const&)
 [150] boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_size(unsigned long, char const*, char const*) [184] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [21]>(char const (&) [21]) [85] void std::__insertion_sort<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass)
 [151] boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::set_first(char const*) [185] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [23]>(char const (&) [23]) [75] void std::__insertion_sort<char*>(char*, char*)
 [152] boost::match_results<char const*, std::allocator<boost::sub_match<char const*> > >::~match_results() [186] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [24]>(char const (&) [24]) [61] void std::__introsort_loop<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, long, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, long, TrafficComparatorClass)
  [65] boost::iterator_range<__gnu_cxx::__normal_iterator<char*, std::string> >::iterator_range<std::string>(std::string&, boost::iterator_range_detail::range_tag) [187] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [27]>(char const (&) [27]) [76] void std::__introsort_loop<char*, long>(char*, char*, long)
 [153] boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>::clone_impl(boost::exception_detail::bad_alloc_ const&) [122] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [29]>(char const (&) [29]) [77] void std::__final_insertion_sort<char*>(char*, char*)
 [154] boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>::clone_impl(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> const&) [188] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [32]>(char const (&) [32]) [84] void std::sort<__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass>(__gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, __gnu_cxx::__normal_iterator<std::pair<unsigned int, map_element>*, std::vector<std::pair<unsigned int, map_element>, std::allocator<std::pair<unsigned int, map_element> > > >, TrafficComparatorClass)
 [155] boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>::clone_impl(boost::exception_detail::bad_exception_ const&) [189] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [36]>(char const (&) [36]) [50] __gnu_cxx::__normal_iterator<char*, std::string> std::find_if<__gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char>)
 [156] boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>::clone_impl(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> const&) [190] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [40]>(char const (&) [40]) [51] __gnu_cxx::__normal_iterator<char*, std::string> std::__find_if<__gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char> >(__gnu_cxx::__normal_iterator<char*, std::string>, __gnu_cxx::__normal_iterator<char*, std::string>, boost::algorithm::detail::is_any_ofF<char>, std::random_access_iterator_tag)
 [118] boost::exception_detail::copy_boost_exception(boost::exception*, boost::exception const*) [191] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [41]>(char const (&) [41]) [15] ascii2prefix
 [157] boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_alloc_>() [192] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [43]>(char const (&) [43]) [7] comp_with_mask
 [158] boost::exception_ptr boost::exception_detail::get_static_exception_object<boost::exception_detail::bad_exception_>() [193] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [63]>(char const (&) [63]) [16] make_and_lookup
  [94] boost::condition_variable::condition_variable() [194] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [64]>(char const (&) [64]) [17] my_inet_pton
  [96] boost::mutex::mutex() [195] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [76]>(char const (&) [76]) [18] patricia_lookup
 [102] boost::detail::weak_count::operator=(boost::detail::shared_count const&) [196] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <char [9]>(char const (&) [9]) [19] patricia_process
 [103] boost::detail::shared_count::shared_count<boost::detail::thread_data<void (*)()> >(boost::detail::thread_data<void (*)()>*) [197] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <std::string>(std::string const&) [9] patricia_search_best
 [159] boost::detail::shared_count::shared_count<boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_alloc_>*) [100] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <unsigned int>(unsigned int const&) [5] patricia_search_best2
 [160] boost::detail::shared_count::shared_count<boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_> >(boost::exception_detail::clone_impl<boost::exception_detail::bad_exception_>*) [198] log4cpp::CategoryStream& log4cpp::CategoryStream::operator<< <unsigned long>(unsigned long const&)
```

perf top:
```bash
Events: 197K cycles
 45.78%  fastnetmon           [.] process_packet(simple_packet&)
  8.51%  libpfring.so         [.] ixgbe_recv_burst
  8.45%  fastnetmon           [.] patricia_search_best2
  7.71%  fastnetmon           [.] zc_packet_consumer_thread(void*)
  5.60%  [vdso]               [.] 0x7fff8a7fd70c
  5.28%  libpfring.so         [.] pfring_parse_pkt
  4.91%  libpfring.so         [.] __pfring_zc_spsc_send_pkt
  3.52%  fastnetmon           [.] parse_packet_pf_ring(pfring_pkthdr const*, unsigned char const*, unsigned char const*)
  2.87%  libpfring.so         [.] __pfring_zc_balancer_worker_thread_bursts
  2.17%  libc-2.13.so         [.] __memcmp_sse4_1
  1.40%  fastnetmon           [.] get_packet_direction(unsigned int, unsigned int, unsigned long&)
  1.07%  fastnetmon           [.] comp_with_mask
  0.82%  libpfring.so         [.] __pfring_zc_spsc_recv_pkt
  0.54%  fastnetmon           [.] std::_Rb_tree<unsigned long, std::pair<unsigned long const, std::vector<map_element, std::allocator<map_ele
  0.27%  libpfring.so         [.] pfring_zc_pkt_buff_data
  0.27%  libc-2.13.so         [.] __gettimeofday
  0.21%  fastnetmon           [.] rr_distribution_func(pfring_zc_pkt_buff*, void*, void*)
  0.18%  libpfring.so         [.] pfring_zc_recv_pkt
  0.13%  fastnetmon           [.] memcmp@plt
  0.06%  libpfring.so         [.] gettimeofday@plt
  0.05%  libc-2.13.so         [.] __libc_enable_asynccancel
  0.03%  libc-2.13.so         [.] __GI___libc_nanosleep
  0.02%  libc-2.13.so         [.] time
  0.02%  [ixgbe]              [.] 0x5f1ed407
  0.02%  libc-2.13.so         [.] usleep
  0.01%  libpfring.so         [.] ixgbe_82599_init
  0.01%  libc-2.13.so         [.] __libc_disable_asynccancel
  0.01%  libpfring.so         [.] __pfring_zc_spsc_sync_queue
  0.01%  perf_3.2             [.] dso__find_symbol
  0.01%  perf_3.2             [.] 0x221eb
  0.00%  libslang.so.2.2.4    [.] 0x9b5d4
  0.00%  libpfring.so         [.] usleep@plt
  0.00%  perf_3.2             [.] eprintf
  0.00%  perf_3.2             [.] maps__find
  0.00%  perf_3.2             [.] __hists__add_entry
  0.00%  perf_3.2             [.] perf_event__preprocess_sample
  0.00%  perf_3.2             [.] perf_event__parse_sample
```