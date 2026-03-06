jects, true ); // phpcs:ignore WordPress.PHP.DevelopmentFunctions -- Used for PHP export.
			$args         = $this->get_taxonomy_args( $post, false );

			// Restore original metabox callback.
			if ( ! empty( $args['meta_box_cb'] ) && ! empty( $post['meta_box_cb'] ) ) {
				$args['meta_box_cb'] = $post['meta_box_cb'];
			}

			$args = var_export( $args, true ); // phpcs:ignore WordPress.PHP.DevelopmentFunctions -- Used for PHP export.

			if ( ! $args ) {
				return $return;
			}

			$args    = $this->format_code_for_export( $args );
			$objects = $this->format_code_for_export( $objects );

			$return .= "register_taxonomy( '{$taxonomy_key}', {$objects}, {$args} );\r\n";

			return esc_textarea( $return );
		}

		/**
		 * Flush rewrite rules whenever anything changes about a taxonomy.
		 *
		 * @since 6.1
		 *
		 * @param array $post The main post type array.
		 */
		public function flush_post_cache( $post ) {
			// Bail early if we won't be able to register/unregister the taxonomy.
			if ( ! isset( $post['taxonomy'] ) ) {
				return;
			}

			// Temporarily unregister the taxonomy so that we can re-register with the latest args below.
			if ( empty( $post['active'] ) || taxonomy_exists( $post['taxonomy'] ) ) {
				unregister_taxonomy( $post['taxonomy'] );
			}

			// When this is being called, the post type may not have been registered yet, so we do it now.
			if ( ! empty( $post['active'] ) ) {
				$post['object_type'] = isset( $post['object_type'] ) ? (array) $post['object_type'] : array();
				register_taxonomy( $post['taxonomy'], $post['object_type'], $this->get_taxonomy_args( $post ) );
			}

			parent::flush_post_cache( $post );
			flush_rewrite_rules();
		}

		/**
		 * Translates an ACF post.
		 *
		 * @since 6.1
		 *
		 * @param array $post The field group array.
		 * @return array
		 */
		public function translate_post( $post = array() ) {
			// Get settings.
			$l10n            = acf_get_setting( 'l10n' );
			$l10n_textdomain = acf_get_setting( 'l10n_textdomain' );

			// Translate field settings if textdomain is set.
			if ( $l10n && $l10n_textdomain ) {
				$post['title']       = acf_translate( $post['title'] );
				$post['description'] = acf_translate( $post['description'] );
				foreach ( $post['labels'] as $key => $label ) {
					$post['labels'][ $key ] = acf_translate( $label );
				}

				/**
				 * Filters the post array to translate strings.
				 *
				 * @date    12/02/2014
				 * @since   5.0.0
				 *
				 * @param   array $post The post array.
				 */
				$post = apply_filters( "acf/translate_{$this->hook_name}", $post );
			}

			return $post;
		}

		/**
		 * Prepares an ACF taxonomy for import.
		 *
		 * @since 6.3.10
		 *
		 * @param array $post The ACF post array.
		 * @return array
		 */
		public function prepare_post_for_import( $post ) {
			if ( ! acf_get_setting( 'enable_meta_box_cb_edit' ) && ( ! empty( $post['meta_box_cb'] ) || ! empty( $post['meta_box_sanitize_cb'] ) ) ) {
				$post['meta_box_cb']          = '';
				$post['meta_box_sanitize_cb'] = '';

				if ( ! empty( $post['meta_box'] ) && 'custom' === $post['meta_box'] ) {
					$post['meta_box'] = 'default';
				}

				if ( ! empty( $post['ID'] ) ) {
					$existing_post = $this->get_post( $post['ID'] );

					if ( is_array( $existing_post ) ) {
						$post['meta_box']             = ! empty( $existing_post['meta_box'] ) ? (string) $existing_post['meta_box'] : '';
						$post['meta_box_cb']          = ! empty( $existing_post['meta_box_cb'] ) ? (string) $existing_post['meta_box_cb'] : '';
						$post['meta_box_sanitize_cb'] = ! empty( $existing_post['meta_box_sanitize_cb'] ) ? (string) $existing_post['meta_box_sanitize_cb'] : '';
					}
				}
			}

			return parent::prepare_post_for_import( $post );
		}

		/**
		 * Imports a taxonomy from CPTUI.
		 *
		 * @since 6.1
		 *
		 * @param array $args Arguments from CPTUI.
		 * @return array
		 */
		public function import_cptui_taxonomy( $args ) {
			$acf_args = $this->get_settings_array();

			// Convert string boolean values to proper booleans.
			foreach ( $args as $key => $value ) {
				if ( in_array( $value, array( 'true', 'false' ), true ) ) {
					$args[ $key ] = filter_var( $value, FILTER_VALIDATE_BOOLEAN );
				}
			}

			if ( isset( $args['name'] ) ) {
				$acf_args['taxonomy'] = (string) $args['name'];
				unset( $args['name'] );
			}

			if ( isset( $args['labels'] ) ) {
				$acf_args['labels'] = array_merge( $acf_args['labels'], $args['labels'] );
				unset( $args['labels'] );
			}

			// ACF uses "name" as title, and stores in labels array.
			if ( isset( $args['label'] ) ) {
				$acf_args['title']          = (string) $args['label'];
				$acf_args['labels']['name'] = (string) $args['label'];
				unset( $args['label'] );
			}

			if ( isset( $args['singular_label'] ) ) {
				$acf_args['labels']['singular_name'] = (string) $args['singular_label'];
				unset( $args['singular_label'] );
			}

			// ACF handles the meta_box_cb with two different settings.
			if ( isset( $args['meta_box_cb'] ) ) {
				if ( false === $args['meta_box_cb'] ) {
					$acf_args['meta_box'] = 'disabled';
				} elseif ( ! empty( $args['meta_box_cb'] ) ) {
					$acf_args['meta_box']    = 'custom';
					$acf_args['meta_box_cb'] = $args['meta_box_cb'];
				}

				unset( $args['meta_box_cb'] );
			}

			// ACF handles the query var and query var slug/name differently.
			if ( isset( $args['query_var'] ) ) {
				if ( ! $args['query_var'] ) {
					$acf_args['query_var'] = 'none';
				} elseif ( ! empty( $args['query_var_slug'] ) ) {
					$acf_args['query_var'] = 'custom_query_var';
				} else {
					$acf_args['query_var'] = 'taxonomy_key';
				}

				unset( $args['query_var'] );
			}

			if ( isset( $args['query_var_slug'] ) ) {
				$acf_args['query_var_name'] = (string) $args['query_var_slug'];
				unset( $args['query_var_slug'] );
			}

			if ( isset( $args['rewrite'] ) ) {
				$rewrite = (bool) $args['rewrite'];

				if ( ! $rewrite ) {
					$acf_args['rewrite']['permalink_rewrite'] = 'no_permalink';
				} elseif ( ! empty( $args['rewrite_slug'] ) ) {
					$acf_args['rewrite']['permalink_rewrite'] = 'custom_permalink';
				} else {
					$acf_args['rewrite']['permalink_rewrite'] = 'taxonomy_key';
				}

				unset( $args['rewrite'] );
			}

			if ( isset( $args['rewrite_slug'] ) ) {
				$acf_args['rewrite']['slug'] = (string) $args['rewrite_slug'];
				unset( $args['rewrite_slug'] );
			}

			if ( isset( $args['rewrite_withfront'] ) ) {
				$acf_args['rewrite']['with_front'] = $args['rewrite_withfront'] === '1';
				unset( $args['rewrite_withfront'] );
			}

			if ( isset( $args['rewrite_hierarchical'] ) ) {
				$acf_args['rewrite']['rewrite_hierarchical'] = $args['rewrite_hierarchical'] === '1';
				unset( $args['rewrite_hierarchical'] );
			}

			// CPTUI stores all default_term settings as comma separate values.
			if ( isset( $args['default_term'] ) ) {
				if ( '' !== $args['default_term'] ) {
					$default_term = explode( ',', $args['default_term'] );
					$default_term = array_map( 'trim', $default_term );

					if ( isset( $default_term[0] ) ) {
						$acf_args['default_term']['default_term_enabled'] = true;
						$acf_args['default_term']['default_term_name']    = (string) $default_term[0];
					}

					if ( isset( $default_term[1] ) ) {
						$acf_args['default_term']['default_term_slug'] = (string) $default_term[1];
					}

					if ( isset( $default_term[2] ) ) {
						$acf_args['default_term']['default_term_description'] = (string) $default_term[2];
					}
				}

				unset( $args['default_term'] );
			}

			if ( isset( $args['object_types'] ) ) {
				$acf_args['object_type'] = $args['object_types'];
				unset( $args['object_types'] );
			}

			$acf_args                           = wp_parse_args( $args, $acf_args );
			$acf_args['key']                    = uniqid( 'taxonomy_' );
			$acf_args['advanced_configuration'] = true;
			$acf_args['import_source']          = 'cptui';
			$acf_args['import_date']            = time();

			$existing_taxonomies = acf_get_acf_taxonomies();

			foreach ( $existing_taxonomies as $existing_taxonomy ) {
				// Taxonomy already exists, so we need to update r