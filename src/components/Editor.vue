<script setup>
import { BubbleMenu, Editor, EditorContent} from "@tiptap/vue-3"
import StarterKit from "@tiptap/starter-kit"
import MathExtension from "@aarkue/tiptap-math-extension"
import CodeBlockLowlight from '@tiptap/extension-code-block-lowlight'
import UnderlineExtension from "@tiptap/extension-underline"
import { all, createLowlight } from 'lowlight'
import TaskItem from '@tiptap/extension-task-item'
import TaskList from '@tiptap/extension-task-list'
import Placeholder from "@tiptap/extension-placeholder"
import TextAlign from "@tiptap/extension-text-align"
import Typography from "@tiptap/extension-typography"
import AutoJoiner from "tiptap-extension-auto-joiner"
import GlobalDragHandle from "tiptap-extension-global-drag-handle"
import Highlight from "@tiptap/extension-highlight"

import "katex/dist/katex.min.css"
</script>

<template>
<div class="editor-wrapper">
    <div class="editor-menu">
        <button class="editor-btn hist-btn"
            @click="editor.chain().focus().undo().run()"
            :disable="!editor.can().undo()"
        >
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><path d="M13.427 3.021h-7.427v-3.021l-6 5.39 6 5.61v-3h7.427c3.071 0 5.561 2.356 5.561 5.427 0 3.071-2.489 5.573-5.561 5.573h-7.427v5h7.427c5.84 0 10.573-4.734 10.573-10.573s-4.733-10.406-10.573-10.406z"/></svg>
        </button>
        <button class="editor-btn hist-btn"
            @click="editor.chain().focus().redo().run()"
            :disable="editor.can().undo()"
        >
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><path d="M10.573 3.021h7.427v-3.021l6 5.39-6 5.61v-3h-7.427c-3.071 0-5.561 2.356-5.561 5.427 0 3.071 2.489 5.573 5.561 5.573h7.427v5h-7.427c-5.84 0-10.573-4.734-10.573-10.573s4.733-10.406 10.573-10.406z"/></svg>
        </button>

        <span class="vert-divider"></span>

        <span class="dropdown-wrapper">
            <button class="editor-btn"
                @click="$refs.headerDropdown.classList.toggle('show')"
            >
            Heading 
            <svg clip-rule="evenodd" fill-rule="evenodd" stroke-linejoin="round" stroke-miterlimit="2" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m16.843 10.211c.108-.141.157-.3.157-.456 0-.389-.306-.755-.749-.755h-8.501c-.445 0-.75.367-.75.755 0 .157.05.316.159.457 1.203 1.554 3.252 4.199 4.258 5.498.142.184.36.29.592.29.23 0 .449-.107.591-.291 1.002-1.299 3.044-3.945 4.243-5.498z"/></svg>
            </button>

            <div class="dropdown-body" ref="headerDropdown">
                <button class="editor-btn dropdown-btn" 
                    v-for="item in [1,2,3,4,5,6]"
                    :key="item"
                    @click="editor.chain().focus().toggleHeading({ level: item }).run()"
                    :class="{ 'is-active': editor.isActive('heading', { level: item }) }"
                >
                    Heading {{item}}
                </button>
            </div>
        </span>

        <span class="dropdown-wrapper">
            <button class="editor-btn" 
                @click="$refs.listDropdown.classList.toggle('show')"
            >
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><path d="M4 22h-4v-4h4v4zm0-12h-4v4h4v-4zm0-8h-4v4h4v-4zm3 0v4h17v-4h-17zm0 12h17v-4h-17v4zm0 8h17v-4h-17v4z"/></svg>
            </button>

            <div class="dropdown-body" ref="listDropdown">
                <button class="editor-btn dropdown-btn"
                    @click="editor.chain().focus().toggleBulletList().run()"
                    :class="{ 'is-active': editor.isActive('bulletList') }"
                >
                    <svg clip-rule="evenodd" fill-rule="evenodd" stroke-linejoin="round" stroke-miterlimit="2" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m22 17.75c0-.414-.336-.75-.75-.75h-13.5c-.414 0-.75.336-.75.75s.336.75.75.75h13.5c.414 0 .75-.336.75-.75zm-18.25-2.75c.966 0 1.75.784 1.75 1.75s-.784 1.75-1.75 1.75-1.75-.784-1.75-1.75.784-1.75 1.75-1.75zm18.25-1.25c0-.414-.336-.75-.75-.75h-13.5c-.414 0-.75.336-.75.75s.336.75.75.75h13.5c.414 0 .75-.336.75-.75zm-18.25-3.75c.966 0 1.75.784 1.75 1.75s-.784 1.75-1.75 1.75-1.75-.784-1.75-1.75.784-1.75 1.75-1.75zm18.25-.25c0-.414-.336-.75-.75-.75h-13.5c-.414 0-.75.336-.75.75s.336.75.75.75h13.5c.414 0 .75-.336.75-.75zm-18.25-4.75c.966 0 1.75.784 1.75 1.75s-.784 1.75-1.75 1.75-1.75-.784-1.75-1.75.784-1.75 1.75-1.75zm18.25.75c0-.414-.336-.75-.75-.75h-13.5c-.414 0-.75.336-.75.75s.336.75.75.75h13.5c.414 0 .75-.336.75-.75z" fill-rule="nonzero"/></svg>
                    Bullet List
                </button>
                <button class="editor-btn dropdown-btn"
                    @click="editor.chain().focus().toggleOrderedList().run()"
                    :class="{ 'is-active': editor.isActive('orderedList') }"
                >
                    <svg clip-rule="evenodd" fill-rule="evenodd" stroke-linejoin="round" stroke-miterlimit="2" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m22 17.75c0-.414-.336-.75-.75-.75h-14.5c-.414 0-.75.336-.75.75s.336.75.75.75h14.5c.414 0 .75-.336.75-.75zm-18.953-1.494c-.621 0-.578.751-.06.751.108.003.371-.076.52.079.218.228.07.693-.293.693-.258 0-.349-.202-.456-.488-.123-.355-.758-.26-.758.203 0 .34.416 1.006 1.21 1.006.187 0 .358-.03.514-.09.474-.181.765-.619.765-1.054 0-.29-.129-.58-.418-.794.671-.726.046-1.562-.815-1.562-.75 0-1.162.49-1.162.864 0 .306.254.404.376.404.395 0 .329-.283.494-.482.104-.13.501-.124.501.174 0 .358-.518.306-.418.296zm18.953-2.506c0-.414-.336-.75-.75-.75h-14.5c-.414 0-.75.336-.75.75s.336.75.75.75h14.5c.414 0 .75-.336.75-.75zm-18.785-1.032c.214-.21.511-.426.8-.686.805-.713.535-2.002-.77-2.002-.813 0-1.24.596-1.24 1.028 0 .478.513.548.708.308.176-.212.152-.595.519-.595.346 0 .517.373.097.792-.065.065-1.065.825-1.258 1.246-.043.096-.071.19-.071.283 0 .159.127.438.494.438h1.597c.344 0 .434-.256.434-.404 0-.314-.284-.408-.497-.408zm18.785-2.968c0-.414-.336-.75-.75-.75h-14.5c-.414 0-.75.336-.75.75s.336.75.75.75h14.5c.414 0 .75-.336.75-.75zm-19.04-1.738c0 .226.113.497.439.497.015 0 .443.032.443-.58v-2.45c0-.335-.206-.479-.401-.479-.224 0-.272.108-.414.306-.183.254-.369.387-.631.511-.23.108-.396.181-.396.428 0 .208.173.388.378.388.18 0 .434-.169.582-.271zm19.04-2.262c0-.414-.336-.75-.75-.75h-14.5c-.414 0-.75.336-.75.75s.336.75.75.75h14.5c.414 0 .75-.336.75-.75z" fill-rule="nonzero"/></svg>
                    Ordered List
                </button>
                <button class="editor-btn dropdown-btn"
                    @click="editor.chain().focus().toggleTaskList().run()"
                    :class="{ 'is-active': editor.isActive('taskList') }"
                >
                    <svg clip-rule="evenodd" fill-rule="evenodd" stroke-linejoin="round" stroke-miterlimit="2" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m22 17.75c0-.414-.336-.75-.75-.75h-12.5c-.414 0-.75.336-.75.75s.336.75.75.75h12.5c.414 0 .75-.336.75-.75zm-19.806-.537 1.249 1.114c.13.116.293.173.456.173.184 0 .369-.075.504-.222l2.116-2.313c.119-.131.178-.296.178-.459 0-.375-.302-.682-.683-.682-.185 0-.369.074-.504.221l-1.661 1.815-.746-.665c-.131-.116-.292-.173-.454-.173-.379 0-.683.307-.683.682 0 .188.076.374.228.509zm19.806-3.463c0-.414-.336-.75-.75-.75h-12.5c-.414 0-.75.336-.75.75s.336.75.75.75h12.5c.414 0 .75-.336.75-.75zm-19.806-1.449 1.249 1.114c.13.116.293.173.456.173.184 0 .369-.074.504-.222l2.116-2.313c.119-.131.178-.295.178-.459 0-.375-.302-.682-.683-.682-.185 0-.369.074-.504.221l-1.661 1.815-.746-.665c-.131-.116-.292-.173-.454-.173-.379 0-.683.307-.683.683 0 .187.076.374.228.508zm19.806-2.551c0-.414-.336-.75-.75-.75h-12.5c-.414 0-.75.336-.75.75s.336.75.75.75h12.5c.414 0 .75-.336.75-.75zm-19.806-2.361 1.249 1.114c.13.116.293.173.456.173.184 0 .369-.074.504-.221l2.116-2.313c.119-.131.178-.296.178-.46 0-.374-.302-.682-.683-.682-.185 0-.369.074-.504.221l-1.661 1.815-.746-.664c-.131-.116-.292-.173-.454-.173-.379 0-.683.306-.683.682 0 .187.076.374.228.509zm19.806-1.639c0-.414-.336-.75-.75-.75h-12.5c-.414 0-.75.336-.75.75s.336.75.75.75h12.5c.414 0 .75-.336.75-.75z" fill-rule="nonzero"/></svg>
                    Task List
                </button>
            </div>
        </span>
        <button class="editor-btn"
            @click="editor.chain().focus().toggleCodeBlock().run()" 
            :class="{ 'is-active': editor.isActive('codeBlock') }"
        >
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"><path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-8 10.199l-3.64 1.801 3.64 1.796v2.204l-6-2.935v-2.131l6-2.934v2.199zm8 2.866l-6 2.935v-2.204l3.64-1.796-3.64-1.801v-2.199l6 2.935v2.13z"/></svg>
        </button>

        <button class="editor-btn"
            @click="editor.chain().focus().toggleBlockquote().run()"
            :class="{ 'is-active': editor.isActive('blockquote') }"
        >
            <svg width="24" height="24" class="button-icon" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M8 6C8 5.44772 8.44772 5 9 5H16C16.5523 5 17 5.44772 17 6C17 6.55228 16.5523 7 16 7H9C8.44772 7 8 6.55228 8 6Z"></path><path fill-rule="evenodd" clip-rule="evenodd" d="M4 3C4.55228 3 5 3.44772 5 4L5 20C5 20.5523 4.55229 21 4 21C3.44772 21 3 20.5523 3 20L3 4C3 3.44772 3.44772 3 4 3Z"></path><path fill-rule="evenodd" clip-rule="evenodd" d="M8 12C8 11.4477 8.44772 11 9 11H20C20.5523 11 21 11.4477 21 12C21 12.5523 20.5523 13 20 13H9C8.44772 13 8 12.5523 8 12Z"></path><path fill-rule="evenodd" clip-rule="evenodd" d="M8 18C8 17.4477 8.44772 17 9 17H16C16.5523 17 17 17.4477 17 18C17 18.5523 16.5523 19 16 19H9C8.44772 19 8 18.5523 8 18Z"></path></svg>
        </button>

        <span class="vert-divider"></span>

        <span class="dropdown-wrapper">
            <button class="editor-btn"
                @click="$refs.justifyDropdown.classList.toggle('show')"
            >
            <svg v-if="editor.isActive({ textAlign: 'left' })" class="icon" clip-rule="evenodd" fill-rule="evenodd" stroke-linejoin="round" stroke-miterlimit="2" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m17 17.75c0-.414-.336-.75-.75-.75h-13.5c-.414 0-.75.336-.75.75s.336.75.75.75h13.5c.414 0 .75-.336.75-.75zm5-4c0-.414-.336-.75-.75-.75h-18.5c-.414 0-.75.336-.75.75s.336.75.75.75h18.5c.414 0 .75-.336.75-.75zm-9-4c0-.414-.336-.75-.75-.75h-9.5c-.414 0-.75.336-.75.75s.336.75.75.75h9.5c.414 0 .75-.336.75-.75zm7-4c0-.414-.336-.75-.75-.75h-16.5c-.414 0-.75.336-.75.75s.336.75.75.75h16.5c.414 0 .75-.336.75-.75z" fill-rule="nonzero"/></svg>
            <svg v-if="editor.isActive({ textAlign: 'center' })" class="icon" clip-rule="evenodd" fill-rule="evenodd" stroke-linejoin="round" stroke-miterlimit="2" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m6 17.75c0-.414.336-.75.75-.75h10.5c.414 0 .75.336.75.75s-.336.75-.75.75h-10.5c-.414 0-.75-.336-.75-.75zm-4-4c0-.414.336-.75.75-.75h18.5c.414 0 .75.336.75.75s-.336.75-.75.75h-18.5c-.414 0-.75-.336-.75-.75zm0-4c0-.414.336-.75.75-.75h18.5c.414 0 .75.336.75.75s-.336.75-.75.75h-18.5c-.414 0-.75-.336-.75-.75zm4-4c0-.414.336-.75.75-.75h10.5c.414 0 .75.336.75.75s-.336.75-.75.75h-10.5c-.414 0-.75-.336-.75-.75z" fill-rule="nonzero"/></svg>
            <svg v-if="editor.isActive({ textAlign: 'right' })" class="icon" clip-rule="evenodd" fill-rule="evenodd" stroke-linejoin="round" stroke-miterlimit="2" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m7 17.75c0-.414.336-.75.75-.75h13.5c.414 0 .75.336.75.75s-.336.75-.75.75h-13.5c-.414 0-.75-.336-.75-.75zm-5-4c0-.414.336-.75.75-.75h18.5c.414 0 .75.336.75.75s-.336.75-.75.75h-18.5c-.414 0-.75-.336-.75-.75zm9-4c0-.414.336-.75.75-.75h9.5c.414 0 .75.336.75.75s-.336.75-.75.75h-9.5c-.414 0-.75-.336-.75-.75zm-7-4c0-.414.336-.75.75-.75h16.5c.414 0 .75.336.75.75s-.336.75-.75.75h-16.5c-.414 0-.75-.336-.75-.75z" fill-rule="nonzero"/></svg>
            </button>

            <span class="dropdown-body" ref="justifyDropdown">
                <button class="editor-btn dropdown-btn"
                    @click="editor.chain().focus().setTextAlign('left').run()"
                    :class="{ 'is-active': editor.isActive({ textAlign: 'left' }) }"
                >
                    <svg class="icon" clip-rule="evenodd" fill-rule="evenodd" stroke-linejoin="round" stroke-miterlimit="2" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m17 17.75c0-.414-.336-.75-.75-.75h-13.5c-.414 0-.75.336-.75.75s.336.75.75.75h13.5c.414 0 .75-.336.75-.75zm5-4c0-.414-.336-.75-.75-.75h-18.5c-.414 0-.75.336-.75.75s.336.75.75.75h18.5c.414 0 .75-.336.75-.75zm-9-4c0-.414-.336-.75-.75-.75h-9.5c-.414 0-.75.336-.75.75s.336.75.75.75h9.5c.414 0 .75-.336.75-.75zm7-4c0-.414-.336-.75-.75-.75h-16.5c-.414 0-.75.336-.75.75s.336.75.75.75h16.5c.414 0 .75-.336.75-.75z" fill-rule="nonzero"/></svg>
                </button>

                <button class="editor-btn dropdown-btn"
                    @click="editor.chain().focus().setTextAlign('center').run()"
                    :class="{ 'is-active': editor.isActive({ textAlign: 'center' }) }"
                >
                    <svg class="icon" clip-rule="evenodd" fill-rule="evenodd" stroke-linejoin="round" stroke-miterlimit="2" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m6 17.75c0-.414.336-.75.75-.75h10.5c.414 0 .75.336.75.75s-.336.75-.75.75h-10.5c-.414 0-.75-.336-.75-.75zm-4-4c0-.414.336-.75.75-.75h18.5c.414 0 .75.336.75.75s-.336.75-.75.75h-18.5c-.414 0-.75-.336-.75-.75zm0-4c0-.414.336-.75.75-.75h18.5c.414 0 .75.336.75.75s-.336.75-.75.75h-18.5c-.414 0-.75-.336-.75-.75zm4-4c0-.414.336-.75.75-.75h10.5c.414 0 .75.336.75.75s-.336.75-.75.75h-10.5c-.414 0-.75-.336-.75-.75z" fill-rule="nonzero"/></svg>
                </button>

                <button class="editor-btn dropdown-btn"
                    @click="editor.chain().focus().setTextAlign('right').run()"
                    :class="{ 'is-active': editor.isActive({ textAlign: 'right' }) }"
                >
                    <svg class="icon" clip-rule="evenodd" fill-rule="evenodd" stroke-linejoin="round" stroke-miterlimit="2" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="m7 17.75c0-.414.336-.75.75-.75h13.5c.414 0 .75.336.75.75s-.336.75-.75.75h-13.5c-.414 0-.75-.336-.75-.75zm-5-4c0-.414.336-.75.75-.75h18.5c.414 0 .75.336.75.75s-.336.75-.75.75h-18.5c-.414 0-.75-.336-.75-.75zm9-4c0-.414.336-.75.75-.75h9.5c.414 0 .75.336.75.75s-.336.75-.75.75h-9.5c-.414 0-.75-.336-.75-.75zm-7-4c0-.414.336-.75.75-.75h16.5c.414 0 .75.336.75.75s-.336.75-.75.75h-16.5c-.414 0-.75-.336-.75-.75z" fill-rule="nonzero"/></svg>
                </button>
            </span>
        </span>
    </div>

    <BubbleMenu
        :editor="editor"
        :tippy-options="{ duration: 100 }"
        v-if="editor"
    >
    <div class="bubble-menu">
        <button class="editor-btn"
            @click="editor.chain().focus().toggleBold().run()"
            :class="{ 'is-active': editor.isActive('bold')}"
        >
        <strong>B</strong>
        </button>

        <button class="editor-btn"
            @click="editor.chain().focus().toggleItalic().run()"
            :class="{ 'is-active': editor.isActive('italic')}"
        >
        <em>I</em>
        </button>

        <button class="editor-btn"
            @click="editor.chain().focus().toggleUnderline().run()"
            :class="{ 'is-active': editor.isActive('underline') }"
        >
        <u>U</u>
        </button>

        <button class="editor-btn"
            @click="editor.chain().focus().toggleStrike().run()"
            :class="{ 'is-active': editor.isActive('strike') }"
        >
        <s>S</s>
        </button>  
        
        <span class="vert-divider"></span>
        
        <span class="dropdown-wrapper">
            <button class="editor-btn dropdown-btn"
                @click="$refs.highlightDropdown.classList.toggle('show')"
            >
                <svg width="24" height="24" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M14.7072 4.70711C15.0977 4.31658 15.0977 3.68342 14.7072 3.29289C14.3167 2.90237 13.6835 2.90237 13.293 3.29289L8.69294 7.89286L8.68594 7.9C8.13626 8.46079 7.82837 9.21474 7.82837 10C7.82837 10.2306 7.85491 10.4584 7.90631 10.6795L2.29289 16.2929C2.10536 16.4804 2 16.7348 2 17V20C2 20.5523 2.44772 21 3 21H12C12.2652 21 12.5196 20.8946 12.7071 20.7071L15.3205 18.0937C15.5416 18.1452 15.7695 18.1717 16.0001 18.1717C16.7853 18.1717 17.5393 17.8639 18.1001 17.3142L22.7072 12.7071C23.0977 12.3166 23.0977 11.6834 22.7072 11.2929C22.3167 10.9024 21.6835 10.9024 21.293 11.2929L16.6971 15.8887C16.5105 16.0702 16.2605 16.1717 16.0001 16.1717C15.7397 16.1717 15.4897 16.0702 15.303 15.8887L10.1113 10.697C9.92992 10.5104 9.82837 10.2604 9.82837 10C9.82837 9.73963 9.92992 9.48958 10.1113 9.30297L14.7072 4.70711ZM13.5858 17L9.00004 12.4142L4 17.4142V19H11.5858L13.5858 17Z"></path></svg>
            </button>

            <span ref="highlightDropdown" class="dropdown-body color">
                <button class="color-btn" v-for="val in ['#509568', '#6e92aa', '#743e42', '#583e74', '#6b6524']"
                :key = val
                :style="{backgroundColor: val}"
                @click="editor.chain().focus().toggleHighlight({ color: val }).run()" 
                :class="{ 'is-active': editor.isActive('highlight', { color: val }) }"
                ></button>
            </span>
        </span>
    </div>
    </BubbleMenu>

    <EditorContent class="editor" :editor="editor"></EditorContent>
</div>

</template>

<script>
export default {
    name: "Editor",
    data() {
        return {
            editor: null,
        }
    },
    created() {
      const lowlight = createLowlight(all)

      this.editor = new Editor({
        content: "<p></p>",
        extensions: [
            StarterKit,
            MathExtension.configure({evaluation: true}),
            CodeBlockLowlight.configure({
                lowlight,
                defaultLanguage: "c"
            }),
            UnderlineExtension,
            TaskItem.configure({nested: true}),
            TaskList,
            TextAlign.configure({
                types: ['heading', 'paragraph'],
                defaultAlignment: 'left'
            }),
            Typography,
            AutoJoiner,
            GlobalDragHandle,
            Highlight.configure({multicolor: true}),
            Placeholder.configure({
                placeholder: ({node}) => {
                    if(node.type.name === 'heading') {
                        return "Add a title ..."
                    }
                    if(node.type.name === 'codeBlock') {
                        return "<Write some code/>"
                    }
                    if(node.type.name === 'bulletList' || node.type.name === 'orderedList') {
                        return "Add list item"
                    }
                    if(node.type.name === 'taskList')
                    {
                        return "Add task"
                    }

                    return "Write something ..."
                    // return `${node.type.name}`
                }
            })
        ],
      })
    },
    beforeUnmount() {
      this.editor.destroy()
    },
}
</script>

<style lang="scss">
.editor-wrapper {
    .tiptap {
        outline: 0px solid transparent;
    }

    *{
        box-sizing: border-box;
    }

    :not(ul[data-type="taskList"]).is-empty::before {
        color: var(--background-icon);
        /* color: coral; */
        opacity: 0.5;
        content: attr(data-placeholder);
        float: left;
        height: 0;
        pointer-events: none;
    }

    .drag-handle { background-color: coral;}

    .bubble-menu {
        border: 1px solid var(--editor-icon);
        border-radius: 8px;
        background-color: var(--editor-emphasis);
        position: relative;
        display: flex;
        flex-flow: row;
        justify-items: center;
        align-items: center;
    }
    .bubble-menu .editor-btn {
        background-color: inherit;
    }
    blockquote {
        border-left: 3px solid var(--icon-color);
        margin: 1.5rem 0;
        padding-left: 1rem;
    }
    h1,
    h2,
    h3,
    h4,
    h5,
    h6 {
    line-height: 1.1;
    margin-top: 2.5rem;
    text-wrap: pretty;
    }

    h1,
    h2 {
    margin-top: 3.5rem;
    margin-bottom: 1.5rem;
    }

    h1 {
    font-size: 1.4rem;
    }

    h2 {
    font-size: 1.2rem;
    }

    h3 {
    font-size: 1.1rem;
    }

    h4,
    h5,
    h6 {
    font-size: 1rem;
    }

    hr {
    border: none;
    border-top: 1px solid var(--background-emphasis);
    margin: 2rem 0;
    }

    .editor-wrapper
    {
        width: 100%;
        height: 100%;
        flex: 1 1 0;
    }

    .dropdown-wrapper {
        width: fit-content;
        margin: none;
        display: inline-block;
    }

    .editor-menu
    {
        display: flex;
        flex-flow: row nowrap;
        justify-content: center;
        align-items: center;
        /* border: 1px solid var(--icon-color); */
    }
    .vert-divider
    {
        display: inline-block; /* Allows you to set height and width */
        height: 1em; /* Adjust as needed */
        width: 2px; /* Adjust as needed */
        border-left: 1px solid var(--editor-icon); /* Adjust thickness and color */
    }
    .editor-btn
    {
        padding: 0.25em;
        font-size: .875rem;
        font-weight: 500;
        font-feature-settings: "salt" on, "cv01" on;
        line-height: 1.15;
        height: 2rem;
        min-width: 2rem;
        border: none;
        padding: .5rem;
        background-color: transparent;
        border-radius: 8px;
    }
    .editor-btn:hover, .editor-btn.is-active{
        background-color: #1a1a1a;
    }

    .editor-btn svg
    {
        width: 1em;
        height: 1em;
        fill: var(--icon-color);
    }

    .color-btn {
        border-radius: 50%;
        width: 1.5em;
        height: 1.5em;
        padding: 0;

        &.is-active {
            border: 1px solid var(--editor-icon);
        }
    }

    .dropdown-body
    {
        position: absolute;
        display: flex;
        flex-flow: column nowrap;
        background-color: var(--background-light);
        z-index: 1;
        border-radius:  0 0.5em 0.5em 0.5em;
        /* box-shadow: 0 3px 5px -1px var(--background-em); */
        padding: 0.25em;
        display: none;

        &.color {
            gap: 0.5em;
        }
    }
    .dropdown-body.show
    {
        display: flex;
    }
    .dropdown-btn
    {
        text-align: left;
        display: flex;
        flex-flow: row nowrap;
        align-items: center;
        gap: 0.5em;
    }
    .dropdown-btn svg {
        width: 1em;
        height: 1em;
    }
    .icon {
        width: 1.5em;
        height: 1.5em;
    } 

    ul[data-type="taskList"] {
        list-style: none;
        margin-left: 0;
        padding: 0;
        width: 100%;
    }
    ul[data-type="taskList"] li {
        align-items: center;
        display: flex;
    }
    ul[data-type="taskList"] li > label {
        flex: 0 0 auto;
        margin-right: 0.5rem;
        user-select: none;
    }
    ul[data-type="taskList"] li > div {
        flex: 1 1 auto;
    }

    ul[data-type="taskList"] input[type="checkbox"] {
        cursor: pointer;
    }
    ul[data-type="taskList"] {
        margin: 0;
    }

    pre {
        background: var(--editor-shadow);
        width: fit-content;
        border-radius: 0.5rem;
        color: var(--white);
        font-family: 'JetBrainsMono', monospace;
        margin: auto;
        padding: 0.75rem 1rem;
    }
    code {
        background: none;
        color: inherit;
        font-size: 0.8rem;
        padding: 0;
    }

    /* Code styling */
    .hljs-comment,
    .hljs-quote {
        color: #616161;
    }

    .hljs-variable,
    .hljs-template-variable,
    .hljs-attribute,
    .hljs-tag,
    .hljs-name,
    .hljs-regexp,
    .hljs-link,
    .hljs-name,
    .hljs-selector-id,
    .hljs-selector-class {
        color: #f98181;
    }

    .hljs-number,
    .hljs-meta,
    .hljs-built_in,
    .hljs-builtin-name,
    .hljs-literal,
    .hljs-type,
    .hljs-params {
        color: #fbbc88;
    }

    .hljs-string,
    .hljs-symbol,
    .hljs-bullet {
        color: #b9f18d;
    }

    .hljs-title,
    .hljs-section {
        color: #faf594;
    }

    .hljs-keyword,
    .hljs-selector-tag {
        color: #70cff8;
    }

    .hljs-emphasis {
        font-style: italic;
    }

    .hljs-strong {
        font-weight: 700;
    }
}
</style>
